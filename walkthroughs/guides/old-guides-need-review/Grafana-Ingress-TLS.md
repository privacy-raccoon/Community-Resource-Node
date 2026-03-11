# Grafana — Traefik Ingress with TLS

Sets up Grafana behind K3s's built-in Traefik ingress controller on a dedicated internal HTTPS port, with TLS managed by cert-manager. Replaces the Grafana-native TLS + NodePort approach.

**Advantages over the previous approach:**
- TLS terminated once at Traefik — Grafana runs plain HTTP internally as intended
- cert-manager handles renewal automatically — no CronJob needed
- Import the CA cert once on your machines and all future renewals are trusted silently
- Access via a hostname instead of a raw IP and port number

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Step 1 — Add a dedicated Traefik entrypoint](#step-1--add-a-dedicated-traefik-entrypoint)
3. [Step 2 — Set up a cert-manager issuer](#step-2--set-up-a-cert-manager-issuer)
4. [Step 3 — Update values.yaml](#step-3--update-valuesyaml)
5. [Step 4 — Apply the changes](#step-4--apply-the-changes)
6. [Step 5 — Trust the CA certificate on your machines](#step-5--trust-the-ca-certificate-on-your-machines)
7. [Step 6 — Verify](#step-6--verify)

---

## Prerequisites

- K3s running with Traefik (the default K3s setup)
- `victoria-metrics-k8s-stack` deployed via Helm
- cert-manager already installed (deployed as part of the ESS setup)
- A hostname for Grafana — either a real DNS entry or a `/etc/hosts` entry on each machine you access it from (e.g. `grafana.internal`)

To find your K3s node IP if needed:

```bash
hostname -I
```

---

## Step 1 — Add a dedicated Traefik entrypoint

K3s manages Traefik via a `HelmChartConfig` resource. Adding a new block to this file gives Traefik a dedicated entrypoint for internal monitoring traffic, keeping it separate from the ESS traffic on port 443.

Create or edit `/var/lib/rancher/k3s/server/manifests/traefik-config.yaml` on the K3s node. If the file already exists (e.g. from ESS reverse proxy configuration), add the `monitoring` block inside the existing `ports:` section rather than creating a duplicate.

```yaml
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: traefik
  namespace: kube-system
spec:
  valuesContent: |-
    ports:
      monitoring:
        port: 9443
        expose:
          default: true
        exposedPort: 9443
        protocol: TCP
```

K3s applies this automatically within a few seconds. Verify the new port appears on the Traefik service:

```bash
kubectl get svc traefik -n kube-system
```

You should see `9443:xxxxx/TCP` in the PORTS column alongside the existing 80 and 443 entries.

> The entrypoint is named `monitoring` — this name is used in the ingress annotation in Step 3.

---

## Step 2 — Set up a cert-manager issuer

Choose the option that matches your setup.

### Option A — Private CA (recommended for internal-only hostnames)

This creates a private certificate authority inside the cluster. You import the CA certificate once on each machine and all future Grafana cert renewals are automatically trusted — no re-importing needed.

Apply the following to create the CA:

```bash
kubectl apply -f - <<EOF
# Step 1: A self-signed issuer used only to bootstrap the CA certificate
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: selfsigned-bootstrap
spec:
  selfSigned: {}
---
# Step 2: The CA certificate itself, issued by the bootstrap issuer
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: internal-ca
  namespace: cert-manager
spec:
  isCA: true
  commonName: internal-ca
  secretName: internal-ca-secret
  privateKey:
    algorithm: ECDSA
    size: 256
  issuerRef:
    name: selfsigned-bootstrap
    kind: ClusterIssuer
---
# Step 3: The CA issuer that all internal services will use
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: internal-ca
spec:
  ca:
    secretName: internal-ca-secret
EOF
```

Verify the CA issuer is ready:

```bash
kubectl get clusterissuer internal-ca
```

The READY column should show `True` within a few seconds.

### Option B — Let's Encrypt (if your hostname is publicly resolvable)

If your Grafana hostname (e.g. `monitoring.thedigitalethos.org`) has a public DNS record pointing at your node — even if access is restricted to your VPN — you can reuse the `letsencrypt-prod` ClusterIssuer already configured for ESS. No additional setup is needed; just use `letsencrypt-prod` as the issuer name in Step 3 instead of `internal-ca`.

---

## Step 3 — Update values.yaml

Open `victoria-metrics-helm-reference/charts/victoria-metrics-k8s-stack/values.yaml` and make the following changes to the `grafana:` block starting at **line 1110**.

### Remove the previous NodePort and TLS configuration

Delete these three blocks that were added for the previous setup:

```yaml
# DELETE this block
service:
  type: NodePort
  nodePort: 32000

# DELETE this block
grafana.ini:
  server:
    protocol: https
    cert_file: /etc/grafana/tls/tls.crt
    cert_key: /etc/grafana/tls/tls.key

# DELETE this block
extraSecretMounts:
  - name: grafana-tls
    secretName: grafana-tls
    mountPath: /etc/grafana/tls
    readOnly: true
```

### Enable the built-in ingress

The `grafana:` block already has an `ingress:` section at line 1139 — it just needs to be enabled and configured. Replace the existing `ingress:` block with:

```yaml
  ingress:
    enabled: true
    ingressClassName: traefik
    annotations:
      cert-manager.io/cluster-issuer: "internal-ca"
      traefik.ingress.kubernetes.io/router.entrypoints: monitoring
      traefik.ingress.kubernetes.io/router.tls: "true"
    labels: {}
    path: /
    pathType: Prefix
    hosts:
      - grafana.internal      # replace with your chosen hostname
    tls:
      - secretName: grafana-ingress-tls
        hosts:
          - grafana.internal  # replace with your chosen hostname
```

If using Let's Encrypt (Option B), change `internal-ca` to `letsencrypt-prod`.

### Revert vmScrape to plain HTTP

Grafana is back on plain HTTP internally so the `scheme` and `tlsConfig` overrides from the previous setup must be removed. Replace the `vmScrape:` block with the original:

```yaml
  vmScrape:
    enabled: true
    spec:
      selector:
        matchLabels:
          app.kubernetes.io/name: '{{ include "grafana.name" .Subcharts.grafana }}'
      endpoints:
        - port: '{{ .Values.grafana.service.portName }}'
```

### Final grafana: block

After all edits the `grafana:` section should look like this:

```yaml
grafana:
  enabled: true
  # all values for grafana helm chart can be specified here
  sidecar:
    datasources:
      enabled: true
      label: grafana_datasource
      labelValue: "1"
    dashboards:
      provider:
        name: default
        orgid: 1
      folder: /var/lib/grafana/dashboards
      defaultFolderName: default
      enabled: true
      multicluster: false
      label: grafana_dashboard
      labelValue: "1"

  # -- Create datasource configmap even if grafana deployment has been disabled
  forceDeployDatasource: false

  ingress:
    enabled: true
    ingressClassName: traefik
    annotations:
      cert-manager.io/cluster-issuer: "internal-ca"
      traefik.ingress.kubernetes.io/router.entrypoints: monitoring
      traefik.ingress.kubernetes.io/router.tls: "true"
    labels: {}
    path: /
    pathType: Prefix
    hosts:
      - grafana.internal
    tls:
      - secretName: grafana-ingress-tls
        hosts:
          - grafana.internal

  # -- Grafana VM scrape config
  vmScrape:
    enabled: true
    spec:
      selector:
        matchLabels:
          app.kubernetes.io/name: '{{ include "grafana.name" .Subcharts.grafana }}'
      endpoints:
        - port: '{{ .Values.grafana.service.portName }}'
```

---

## Step 4 — Apply the changes

Delete the old TLS secret from the previous setup first:

```bash
kubectl delete secret grafana-tls -n victoria-metrics
```

Then apply the updated Helm values:

```bash
helm upgrade --install vm victoria-metrics/victoria-metrics-k8s-stack \
  -n victoria-metrics \
  -f values.yaml
```

Wait for Grafana to finish rolling out:

```bash
kubectl rollout status deployment -l app.kubernetes.io/name=grafana -n victoria-metrics
```

Verify cert-manager has issued the certificate:

```bash
kubectl get certificate -n victoria-metrics
```

The READY column should show `True`. If it stays `False`, check the cert-manager logs:

```bash
kubectl describe certificate grafana-ingress-tls -n victoria-metrics
kubectl logs -n cert-manager deploy/cert-manager | tail -30
```

---

## Step 5 — Trust the CA certificate on your machines

> This step only applies to **Option A (Private CA)**. Skip it if you used Let's Encrypt.

Unlike the previous self-signed cert approach, you only need to do this once. All future renewals cert-manager issues from `internal-ca` will be trusted automatically.

First, extract the CA certificate:

```bash
kubectl get secret internal-ca-secret -n cert-manager \
  -o jsonpath='{.data.tls\.crt}' | base64 -d > internal-ca.crt
```

Then import it on each machine you use to access Grafana.

### macOS

```bash
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain internal-ca.crt
```

### Windows (run in an elevated PowerShell)

```powershell
Import-Certificate -FilePath "internal-ca.crt" -CertStoreLocation Cert:\LocalMachine\Root
```

### Linux (Debian/Ubuntu)

```bash
sudo cp internal-ca.crt /usr/local/share/ca-certificates/internal-ca.crt
sudo update-ca-certificates
```

### Linux (RHEL/Rocky)

```bash
sudo cp internal-ca.crt /etc/pki/ca-trust/source/anchors/internal-ca.crt
sudo update-ca-trust
```

After importing, restart your browser.

---

## Step 6 — Verify

### Add a hosts entry (if not using real DNS)

On each machine you access Grafana from, add an entry mapping your chosen hostname to the node IP. Replace `<node-ip>` and the hostname as appropriate.

**Linux / macOS** — add to `/etc/hosts`:

```
<node-ip>  grafana.internal
```

**Windows** — add to `C:\Windows\System32\drivers\etc\hosts`:

```
<node-ip>  grafana.internal
```

### Check the ingress

```bash
kubectl get ingress -n victoria-metrics
```

Expected output:

```
NAME      CLASS    HOSTS              ADDRESS      PORTS     AGE
vm-grafana   traefik  grafana.internal   <node-ip>    80, 443   ...
```

### Test the connection

```bash
curl -k https://grafana.internal:9443/api/health
```

If you have already trusted the CA cert, drop the `-k` flag:

```bash
curl https://grafana.internal:9443/api/health
```

Expected response:

```json
{"commit":"...","database":"ok","version":"..."}
```

Then open a browser and navigate to:

```
https://grafana.internal:9443
```
