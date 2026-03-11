# Grafana — NodePort + Self-Signed TLS Setup

Exposes Grafana directly on the node at `https://<node-ip>:32361` without going through an ingress controller. Intended for LAN or VPN access only. Certificates are valid for 90 days and renewed automatically by a Kubernetes CronJob.

There's better ways to do this, this is a "quick and dirty" method to enable TLS encryption to Grafana though. You should probably do it correctly and use an ingress controller and properly set up TLS. 

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Step 1 — Generate a self-signed certificate](#step-1--generate-a-self-signed-certificate)
3. [Step 2 — Create the Kubernetes TLS secret](#step-2--create-the-kubernetes-tls-secret)
4. [Step 3 — Update values.yaml](#step-3--update-valuesyaml)
5. [Step 4 — Apply the changes](#step-4--apply-the-changes)
6. [Step 5 — Verify](#step-5--verify)
7. [Step 6 — Trust the certificate on your machines](#step-6--trust-the-certificate-on-your-machines)
8. [Step 7 — Deploy automated renewal](#step-7--deploy-automated-renewal) (Option A: system cron · Option B: Kubernetes CronJob)
9. [Manual renewal](#manual-renewal)

---

## Prerequisites

- `victoria-metrics-k8s-stack` already deployed via Helm
- `kubectl` configured against the cluster
- `openssl` available on the machine where you run these commands
- K3s node IP known (run `hostname -I` on the node if unsure)

---

## Step 1 — Generate a self-signed certificate

Run these commands on any machine that has `openssl`. Replace `<node-ip>` with the actual IP address of your K3s node on the LAN or VPN interface.

```bash
openssl req -x509 -newkey rsa:4096 -sha256 -days 90 -nodes \
  -keyout grafana-tls.key \
  -out grafana-tls.crt \
  -subj "/CN=grafana" \
  -addext "subjectAltName=IP:<node-ip>"
```

The `subjectAltName` field is required by modern browsers. Without it, browsers will hard-refuse the connection rather than showing a click-through warning.

To include both an IP and a hostname (e.g., if you have a local DNS entry):

```bash
openssl req -x509 -newkey rsa:4096 -sha256 -days 90 -nodes \
  -keyout grafana-tls.key \
  -out grafana-tls.crt \
  -subj "/CN=grafana" \
  -addext "subjectAltName=IP:<node-ip>,DNS:grafana.internal"
```

---

## Step 2 — Create the Kubernetes TLS secret

The cert and key need to be in the same namespace as the Grafana deployment (`vmks`). Adjust the namespace flag if yours is different.

```bash
kubectl create secret tls grafana-tls \
  --cert=grafana-tls.crt \
  --key=grafana-tls.key \
  -n vmks
```

Verify it was created:

```bash
kubectl get secret grafana-tls -n vmks
```

---

## Step 3 — Update values.yaml

Open `victoria-metrics-helm-reference/charts/victoria-metrics-k8s-stack/values.yaml`.

Find the `grafana:` block starting at **line 1110**. You need to add five new sections — `service:`, `"grafana.ini":`, `extraSecretMounts:`, `livenessProbe:`, and `readinessProbe:` — and update `vmScrape:`. The block should look exactly like this after your edits:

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

  # -- Create a NodePort to access Grafana on local network
  service:
    type: NodePort
    nodePort: 32361
    port: 3000

  # -- Enable HTTPS for grafana using a certificate
  "grafana.ini":
    server:
      protocol: https
      cert_file: /etc/grafana/tls/tls.crt
      cert_key: /etc/grafana/tls/tls.key

  extraSecretMounts:
    - name: grafana-tls
      secretName: grafana-tls
      mountPath: /etc/grafana/tls
      readOnly: true

  # -- Change health checks to HTTPS
  livenessProbe:
    httpGet:
      path: /api/health
      port: 3000
      scheme: HTTPS

  readinessProbe:
    httpGet:
      path: /api/health
      port: 3000
      scheme: HTTPS

  # Uncomment the block below, if you want to enable VictoriaMetrics Datasource in Grafana:
  # Note that Grafana will need internet access to install the datasource plugin.
  #
  # plugins:
  # - victoriametrics-metrics-datasource
  # - victoriametrics-logs-datasource

  ingress:
    enabled: false
    ...

  # ── VM metrics scrape (updated for HTTPS) ─────────────────────────────────
  vmScrape:
    enabled: true
    spec:
      selector:
        matchLabels:
          app.kubernetes.io/name: '{{ include "grafana.name" .Subcharts.grafana }}'
      endpoints:
        - port: '{{ .Values.grafana.service.portName }}'
          scheme: https
          tlsConfig:
            insecureSkipVerify: true
```

The `vmScrape` change is required because once Grafana serves HTTPS, VictoriaMetrics' scrape job will fail trying to reach it over plain HTTP. `insecureSkipVerify: true` is needed because the cert is self-signed and not in the cluster's trust store.

---

## Step 4 — Install the Helm chart

```bash
helm install vmks victoria-metrics/victoria-metrics-k8s-stack \
  -n vmks \
  --create-namespace \
  -f values.yaml
```

Wait for the Grafana pod to become ready:

```bash
kubectl rollout status deployment -l app.kubernetes.io/name=grafana -n vmks
```

---

## Step 5 — Verify

Check the service type and port:

```bash
kubectl get svc -n vmks | grep grafana
```

Expected output:

```
vmks-grafana   NodePort   10.x.x.x   <none>   3000:32361/TCP   ...
```

Test the HTTPS connection from the node itself:

```bash
curl -k https://localhost:32361/api/health
```

Expected response:

```json
{"commit":"...","database":"ok","version":"..."}
```

Then open a browser on your LAN/VPN machine and navigate to:

```
https://<node-ip>:32361
```

---

## Step 6 — Trust the certificate on your machines

To get rid of the browser warning permanently, import `grafana-tls.crt` into the certificate store on each machine you use to access Grafana.

> **Note:** Because the cert is self-signed (not issued by a shared CA), each time it is renewed by the CronJob you will need to re-import the new cert on your machines. See [after each automated renewal](#after-each-automated-renewal) for the extraction command.

### macOS

```bash
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain grafana-tls.crt
```

### Windows (run in an elevated PowerShell)

```powershell
Import-Certificate -FilePath "grafana-tls.crt" -CertStoreLocation Cert:\LocalMachine\Root
```

### Linux (Debian/Ubuntu)

```bash
sudo cp grafana-tls.crt /usr/local/share/ca-certificates/grafana.crt
sudo update-ca-certificates
```

### Linux (RHEL/Rocky)

```bash
sudo cp grafana-tls.crt /etc/pki/ca-trust/source/anchors/grafana.crt
sudo update-ca-trust
```

After importing, restart your browser for the change to take effect.

---

## Step 7 — Deploy automated renewal

Two options are provided. **Option A (system cron)** is the simpler and more reliable choice for a single-node K3s setup. **Option B (Kubernetes CronJob)** keeps everything self-contained in the cluster but is experimental as far as this guide is concerned — it has not been verified to work end-to-end and may require additional tuning.

Both options renew on the 1st of every month at 02:00 and produce a fresh 90-day cert.

---

### Option A — System cron job on the K3s node (recommended)

The node already has `openssl` and `kubectl` available, so no RBAC or container images are needed.

Create the cron file:

```bash
cat > /etc/cron.d/grafana-cert-renewer << 'EOF'
0 2 1 * * root \
  openssl req -x509 -newkey rsa:4096 -sha256 -days 90 -nodes \
    -keyout /root/grafana-tls.key \
    -out /root/grafana-tls.crt \
    -subj "/CN=grafana" \
    -addext "subjectAltName=IP:<node-ip>" && \
  kubectl create secret tls grafana-tls \
    --cert=/root/grafana-tls.crt \
    --key=/root/grafana-tls.key \
    -n vmks \
    --dry-run=client -o yaml | kubectl apply -f - && \
  kubectl rollout restart deployment \
    -l app.kubernetes.io/name=grafana \
    -n vmks
EOF
```

Replace `<node-ip>` with your actual node IP before saving.

To test immediately without waiting for the schedule:

```bash
bash /etc/cron.d/grafana-cert-renewer
```

Check that the secret was updated:

```bash
kubectl get secret grafana-tls -n vmks
```

---

### Option B — Kubernetes CronJob (experimental)

> **Note:** This option has not been fully verified. It is documented here for reference but may require debugging before it works reliably in your environment.

The CronJob needs a ConfigMap for your node IP and RBAC permissions to update the secret and restart the deployment.

### Create the manifest file

Save the following as `grafana-cert-renewer.yaml` in this directory:

```yaml
# ── ConfigMap ─────────────────────────────────────────────────────────────────
# Set node_ip to the LAN/VPN IP of your K3s node.
# Set node_ip_extra to an additional SAN if needed (e.g. "DNS:grafana.internal").
# Leave node_ip_extra as an empty string if not needed.
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-cert-config
  namespace: vmks
data:
  node_ip: "<node-ip>"
  node_ip_extra: ""
---
# ── ServiceAccount ────────────────────────────────────────────────────────────
apiVersion: v1
kind: ServiceAccount
metadata:
  name: grafana-cert-renewer
  namespace: vmks
---
# ── Role ──────────────────────────────────────────────────────────────────────
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: grafana-cert-renewer
  namespace: vmks
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["grafana-tls"]
    verbs: ["get", "update", "patch"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "patch"]
---
# ── RoleBinding ───────────────────────────────────────────────────────────────
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: grafana-cert-renewer
  namespace: vmks
subjects:
  - kind: ServiceAccount
    name: grafana-cert-renewer
    namespace: vmks
roleRef:
  kind: Role
  name: grafana-cert-renewer
  apiGroup: rbac.authorization.k8s.io
---
# ── CronJob ───────────────────────────────────────────────────────────────────
# Runs at 02:00 on the 1st of every month.
# initContainer generates a fresh 90-day cert.
# Main container updates the secret in place and rolls the Grafana deployment.
apiVersion: batch/v1
kind: CronJob
metadata:
  name: grafana-cert-renewer
  namespace: vmks
spec:
  schedule: "0 2 1 * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: grafana-cert-renewer
          restartPolicy: OnFailure
          volumes:
            - name: workspace
              emptyDir: {}
          initContainers:
            - name: generate-cert
              image: alpine:3.21
              command:
                - sh
                - -c
                - |
                  apk add --no-cache openssl

                  SAN="IP:${NODE_IP}"
                  if [ -n "${NODE_IP_EXTRA}" ]; then
                    SAN="${SAN},${NODE_IP_EXTRA}"
                  fi

                  openssl req -x509 -newkey rsa:4096 -sha256 -days 90 -nodes \
                    -keyout /workspace/tls.key \
                    -out /workspace/tls.crt \
                    -subj "/CN=grafana" \
                    -addext "subjectAltName=${SAN}"

                  echo "Certificate details:"
                  openssl x509 -in /workspace/tls.crt -noout -subject -dates
              env:
                - name: NODE_IP
                  valueFrom:
                    configMapKeyRef:
                      name: grafana-cert-config
                      key: node_ip
                - name: NODE_IP_EXTRA
                  valueFrom:
                    configMapKeyRef:
                      name: grafana-cert-config
                      key: node_ip_extra
              volumeMounts:
                - name: workspace
                  mountPath: /workspace
          containers:
            - name: apply-cert
              image: bitnami/kubectl:latest
              command:
                - sh
                - -c
                - |
                  kubectl create secret tls grafana-tls \
                    --cert=/workspace/tls.crt \
                    --key=/workspace/tls.key \
                    -n vmks \
                    --dry-run=client -o yaml | kubectl apply -f -

                  kubectl rollout restart deployment \
                    -l app.kubernetes.io/name=grafana \
                    -n vmks

                  kubectl rollout status deployment \
                    -l app.kubernetes.io/name=grafana \
                    -n vmks \
                    --timeout=120s

                  echo "Certificate renewal complete."
              volumeMounts:
                - name: workspace
                  mountPath: /workspace
```

### Edit the ConfigMap

Before applying, open `grafana-cert-renewer.yaml` and replace `<node-ip>` with your actual node IP:

```yaml
data:
  node_ip: "192.168.1.100"   # your real IP here
  node_ip_extra: ""          # e.g. "DNS:grafana.internal" or leave empty
```

### Apply the manifest

```bash
kubectl apply -f grafana-cert-renewer.yaml
```

Verify everything was created:

```bash
kubectl get cronjob,role,rolebinding,serviceaccount -n vmks | grep cert-renewer
```

### Test the job immediately

Don't wait until the 1st of the month — trigger a manual run now to confirm it works:

```bash
kubectl create job grafana-cert-test \
  --from=cronjob/grafana-cert-renewer \
  -n vmks
```

Watch it complete:

```bash
kubectl get pods -n vmks -l job-name=grafana-cert-test -w
```

Check the logs once it finishes:

```bash
# initContainer log (cert generation)
kubectl logs -n vmks \
  -l job-name=grafana-cert-test \
  -c generate-cert

# Main container log (secret update + rollout)
kubectl logs -n vmks \
  -l job-name=grafana-cert-test \
  -c apply-cert
```

Clean up the test job once satisfied:

```bash
kubectl delete job grafana-cert-test -n vmks
```

### Check job history

After the CronJob has run on schedule you can review past runs:

```bash
kubectl get jobs -n vmks | grep cert-renewer
kubectl describe cronjob grafana-cert-renewer -n vmks
```

---

### After each automated renewal

Because each renewal generates a brand-new self-signed cert, you need to re-import it on your machines after each run. Extract the new cert from the secret:

```bash
kubectl get secret grafana-tls -n vmks \
  -o jsonpath='{.data.tls\.crt}' | base64 -d > grafana-tls-renewed.crt
```

Then re-run the relevant trust command from [Step 6](#step-6--trust-the-certificate-on-your-machines) using `grafana-tls-renewed.crt` in place of `grafana-tls.crt`.

> **Tip:** Set a monthly calendar reminder for the 2nd of the month (one day after the CronJob runs) as a prompt to extract and re-import the new cert.

---

## Manual renewal

If you ever need to renew outside of the automated schedule, run the same commands from Steps 1 and 2, then update the secret in place:

```bash
openssl req -x509 -newkey rsa:4096 -sha256 -days 90 -nodes \
  -keyout grafana-tls.key \
  -out grafana-tls.crt \
  -subj "/CN=grafana" \
  -addext "subjectAltName=IP:<node-ip>"

kubectl create secret tls grafana-tls \
  --cert=grafana-tls.crt \
  --key=grafana-tls.key \
  -n vmks \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl rollout restart deployment \
  -l app.kubernetes.io/name=grafana \
  -n vmks
```
