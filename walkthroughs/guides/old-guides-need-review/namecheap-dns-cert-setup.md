# ESS First-Time Deployment: NameCheap DNS Certificate Setup

This guide covers setting up DNS-based TLS certificates for Element Server Suite (ESS)
using NameCheap as the DNS provider. Because NameCheap has no native cert-manager solver,
this uses **acme-dns** as an intermediary — a minimal DNS server that handles only ACME
challenge records. You add CNAME entries in NameCheap pointing to it, and cert-manager
handles renewals automatically from there.

## How it works

```
cert-manager  -->  acme-dns server  <--  Let's Encrypt validates TXT record
                        ^
               CNAME in NameCheap points here
```

---

## Prerequisites

- A running Kubernetes cluster with an ingress controller (Traefik on k3s, or ingress-nginx)
- `kubectl` and `helm` configured against the cluster
- NameCheap domain with API or Advanced DNS access
- cert-manager installed:

```bash
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set crds.enabled=true

# Verify pods are running before continuing
kubectl get pods -n cert-manager
```

---

## Step 1: Deploy acme-dns

acme-dns needs a persistent volume and a public IP so Let's Encrypt can query it.

```yaml
# acme-dns-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: acme-dns
  namespace: cert-manager
spec:
  replicas: 1
  selector:
    matchLabels:
      app: acme-dns
  template:
    metadata:
      labels:
        app: acme-dns
    spec:
      containers:
      - name: acme-dns
        image: joohoi/acme-dns:latest
        ports:
        - containerPort: 53
          protocol: UDP
          name: dns
        - containerPort: 8080
          protocol: TCP
          name: http
        volumeMounts:
        - name: data
          mountPath: /var/lib/acme-dns
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: acme-dns-pvc
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: acme-dns-pvc
  namespace: cert-manager
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Service
metadata:
  name: acme-dns
  namespace: cert-manager
spec:
  type: LoadBalancer
  selector:
    app: acme-dns
  ports:
  - name: dns-udp
    port: 53
    protocol: UDP
    targetPort: 53
  - name: http
    port: 80
    targetPort: 8080
```

```bash
kubectl apply -f acme-dns-deployment.yaml

# Get the public IP — needed for NameCheap and the ClusterIssuer
kubectl get svc acme-dns -n cert-manager
```

---

## Step 2: Register your domain with acme-dns

For each domain getting a certificate, register with acme-dns's HTTP API.
For a wildcard cert (`*.thedigitalethos.org`) one registration covers all subdomains.

```bash
ACME_DNS_IP=<your-acme-dns-external-ip>

curl -s -X POST http://$ACME_DNS_IP/register
```

Save the full JSON response — you need it for Step 4 and Step 5:

```json
{
  "username": "abc123...",
  "password": "def456...",
  "fulldomain": "a1b2c3d4.auth.acme-dns.thedigitalethos.org",
  "subdomain": "a1b2c3d4",
  "allowfrom": []
}
```

---

## Step 3: Configure NameCheap DNS

In the NameCheap **Advanced DNS** panel for your domain, add these records.
Replace `<acme-dns-external-ip>` and `<fulldomain>` with values from the previous steps.

| Type    | Host                       | Value                | TTL |
|---------|----------------------------|----------------------|-----|
| `A`     | `acme-dns`                 | `<acme-dns-external-ip>` | 300 |
| `CNAME` | `_acme-challenge`          | `<fulldomain>`       | 300 |
| `CNAME` | `_acme-challenge.chat`     | `<fulldomain>`       | 300 |
| `CNAME` | `_acme-challenge.matrix`   | `<fulldomain>`       | 300 |
| `CNAME` | `_acme-challenge.account`  | `<fulldomain>`       | 300 |
| `CNAME` | `_acme-challenge.admin`    | `<fulldomain>`       | 300 |
| `CNAME` | `_acme-challenge.mrtc`     | `<fulldomain>`       | 300 |

> If using a wildcard cert, only the single `_acme-challenge` CNAME is required.

DNS propagation through NameCheap can take 10-30 minutes. You can verify propagation
before continuing:

```bash
dig _acme-challenge.thedigitalethos.org CNAME
```

---

## Step 4: Create the acme-dns credentials Secret

Store the registration JSON from Step 2 as a Kubernetes Secret:

```yaml
# acme-dns-secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: acme-dns-credentials
  namespace: cert-manager
type: Opaque
stringData:
  acmedns.json: |
    {
      "thedigitalethos.org": {
        "username": "abc123...",
        "password": "def456...",
        "fulldomain": "a1b2c3d4.auth.acme-dns.thedigitalethos.org",
        "subdomain": "a1b2c3d4",
        "allowfrom": []
      }
    }
```

```bash
kubectl apply -f acme-dns-secret.yaml
```

---

## Step 5: Create the ClusterIssuer

```yaml
# clusterissuer-acmedns.yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-acmedns
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@thedigitalethos.org
    privateKeySecretRef:
      name: letsencrypt-acmedns-account-key
    solvers:
    - dns01:
        acmeDNS:
          host: http://<acme-dns-external-ip>
          accountSecretRef:
            name: acme-dns-credentials
            key: acmedns.json
```

```bash
kubectl apply -f clusterissuer-acmedns.yaml

# Verify the issuer is ready before deploying ESS
kubectl describe clusterissuer letsencrypt-acmedns
# Look for: Status: True, Reason: ACMEAccountRegistered
```

---

## Step 6: Update ess-config.yml

Add the `certManager` block. The ESS chart will auto-generate TLS secret names and
annotate all ingresses — no need to manage individual cert secrets manually.

```yaml
certManager:
  clusterIssuer: letsencrypt-acmedns

serverName: thedigitalethos.org

elementAdmin:
  ingress:
    host: admin.thedigitalethos.org

elementWeb:
  ingress:
    host: chat.thedigitalethos.org

matrixAuthenticationService:
  ingress:
    host: account.thedigitalethos.org
  # ... rest of MAS config

matrixRTC:
  ingress:
    host: mrtc.thedigitalethos.org

synapse:
  ingress:
    host: matrix.thedigitalethos.org
  # ... rest of Synapse config
```

---

## Step 7: Deploy ESS

```bash
helm repo add ess https://helm.element.io
helm repo update

helm install ess ess/matrix-stack \
  --namespace ess --create-namespace \
  --values ess-config.yml
```

---

## Verifying certificates

```bash
# Watch certificate resources being issued
kubectl get certificates -n ess -w

# If a cert is stuck, inspect the active challenge
kubectl get challenges -n ess
kubectl describe challenge <name> -n ess
```

### Common failure reasons

| Symptom | Cause | Fix |
|---------|-------|-----|
| Challenge stuck in `pending` | CNAME not propagated yet | Wait and re-check with `dig` |
| `NXDOMAIN` on `_acme-challenge` | CNAME record missing or wrong host value | Verify record in NameCheap Advanced DNS |
| ClusterIssuer not ready | acme-dns pod not running or no public IP yet | Check `kubectl get svc acme-dns -n cert-manager` |
| Certificate `False` after 10+ min | acme-dns credentials secret has wrong values | Re-check the JSON in `acme-dns-secret.yaml` matches the `/register` response |
