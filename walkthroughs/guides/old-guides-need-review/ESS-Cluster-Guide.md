# ESS Community — Kubernetes Cluster Configuration & Management Guide

This guide covers the configuration and day-to-day management of a Matrix homeserver cluster running the **Element Server Suite (ESS) Community** Helm chart (`matrix-stack`) on Kubernetes, as deployed at `thedigitalethos.org`.

---

## Table of Contents

1. [Stack Overview](#1-stack-overview)
2. [Prerequisites](#2-prerequisites)
3. [DNS & Ports](#3-dns--ports)
4. [Cluster Setup (K3s)](#4-cluster-setup-k3s)
5. [TLS Certificates](#5-tls-certificates)
6. [Values File Structure](#6-values-file-structure)
7. [Installation & Upgrades](#7-installation--upgrades)
8. [Component Configuration](#8-component-configuration)
   - [Synapse](#81-synapse)
   - [Matrix Authentication Service (MAS)](#82-matrix-authentication-service-mas)
   - [Element Web](#83-element-web)
   - [Element Admin](#84-element-admin)
   - [Matrix RTC Backend](#85-matrix-rtc-backend)
   - [Hookshot](#86-hookshot)
9. [Synapse Hardening (secure-homeserver.yaml)](#9-synapse-hardening-secure-homeserveryaml)
10. [Database Configuration](#10-database-configuration)
11. [User Management](#11-user-management)
12. [Maintenance](#12-maintenance)
    - [Upgrading](#121-upgrading)
    - [Backup](#122-backup)
    - [Restore](#123-restore)
13. [Troubleshooting](#13-troubleshooting)
14. [Uninstalling](#14-uninstalling)

---

## 1. Stack Overview

The `matrix-stack` Helm chart (version `26.x`, chart source: `oci://ghcr.io/element-hq/ess-helm/matrix-stack`) deploys a fully integrated Matrix stack. All components are enabled/disabled independently.

| Component | Purpose | Default State |
|---|---|---|
| **Synapse** | Matrix homeserver | Enabled |
| **Matrix Authentication Service (MAS)** | User auth & registration | Enabled |
| **Element Web** | Web chat client | Enabled |
| **Element Admin** | Admin console | Enabled |
| **Matrix RTC Backend** (LiveKit SFU) | Voice/video calls | Enabled |
| **Well-Known Delegation** | Federation & client discovery | Enabled |
| **PostgreSQL** | Internal database (dev/quick-start) | Enabled |
| **Hookshot** | Bot bridge (GitHub, GitLab, JIRA, etc.) | Disabled |

> **Production note:** The bundled PostgreSQL instance is intended for quick-start use only. For production, provision a dedicated external PostgreSQL server and disable the chart-managed instance with `postgres.enabled: false`.

---

## 2. Prerequisites

- Kubernetes >= 1.22 (K3s, microk8s, or any distribution)
- `kubectl` configured against the cluster
- `helm` v3+
- An ingress controller (Traefik is bundled with K3s)
- TLS certificates (Let's Encrypt via cert-manager, wildcard cert, or external reverse proxy)
- Ability to create `PersistentVolumeClaims` (for Synapse media and PostgreSQL data)
- Open firewall ports: TCP 80, TCP 443, TCP 30881, UDP 30882

---

## 3. DNS & Ports

All DNS entries must point to the server/cluster IP. For `thedigitalethos.org`:

| Service | DNS Name |
|---|---|
| Server name (well-known) | `thedigitalethos.org` |
| Synapse | `matrix.thedigitalethos.org` |
| Matrix Authentication Service | `account.thedigitalethos.org` |
| Matrix RTC Backend | `mrtc.thedigitalethos.org` |
| Element Web | `chat.thedigitalethos.org` |
| Element Admin | `admin.thedigitalethos.org` |

**Required open ports:**

| Port | Protocol | Purpose |
|---|---|---|
| 80 | TCP | HTTP (redirects to HTTPS) |
| 443 | TCP | HTTPS for all services |
| 30881 | TCP | Matrix RTC WebRTC (TCP) |
| 30882 | UDP | Matrix RTC WebRTC (muxed UDP) |

> **Warning:** The `serverName` (`thedigitalethos.org`) is permanent. It is embedded in all user IDs, room IDs, and cannot be changed without a full database reset.

---

## 4. Cluster Setup (K3s)

### Install K3s

```bash
curl -sfL https://get.k3s.io | sh -
```

### Configure kubeconfig

```bash
mkdir ~/.kube
export KUBECONFIG=~/.kube/config
sudo k3s kubectl config view --raw > "$KUBECONFIG"
chmod 600 "$KUBECONFIG"
chown "$USER:$USER" "$KUBECONFIG"
# Make persistent
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
```

### Install Helm

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

### Create the ESS namespace

```bash
kubectl create namespace ess
```

### Traefik behind an existing reverse proxy

If ports 80/443 are already in use, configure Traefik to use alternate ports by creating `/var/lib/rancher/k3s/server/manifests/traefik-config.yaml`:

```yaml
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: traefik
  namespace: kube-system
spec:
  valuesContent: |-
    ports:
      web:
        exposedPort: 8080
      websecure:
        exposedPort: 8443
    service:
      spec:
        externalIPs:
        - <external IP from: kubectl get svc/traefik -n kube-system>
```

K3s applies this automatically. Verify with:

```bash
kubectl get svc -n kube-system | grep traefik
```

#### Traefik timeout tuning (large file uploads)

Add the following to the same `traefik-config.yaml` if users experience upload timeouts:

```yaml
ports:
  web:
    transport:
      respondingTimeouts:
        readTimeout: "300s"
        writeTimeout: "300s"
        idleTimeout: "300s"
  websecure:
    transport:
      respondingTimeouts:
        readTimeout: "300s"
        writeTimeout: "300s"
        idleTimeout: "300s"
```

#### IPv4-only clusters

If your kernel has IPv6 disabled, add the following to your values:

```yaml
networking:
  ipFamily: ipv4
```

---

## 5. TLS Certificates

### Option A — Let's Encrypt (cert-manager)

```bash
# Add Jetstack Helm repo
helm repo add jetstack https://charts.jetstack.io --force-update

# Install cert-manager
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --version v1.17.0 \
  --set crds.enabled=true

# Create a ClusterIssuer
kubectl apply -f - <<EOF
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-prod-private-key
    solvers:
      - http01:
          ingress:
            class: traefik
EOF
```

Reference this issuer in your values via an ingress annotation:

```yaml
ingress:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
```

### Option B — Wildcard certificate

```bash
kubectl create secret tls ess-certificate -n ess \
  --cert=path/to/fullchain.pem \
  --key=path/to/privkey.pem
```

Then reference it in values:

```yaml
ingress:
  tlsSecret: ess-certificate
```

### Option C — Individual per-service certificates

```bash
kubectl create secret tls ess-admin-certificate   -n ess --cert=... --key=...
kubectl create secret tls ess-chat-certificate    -n ess --cert=... --key=...
kubectl create secret tls ess-matrix-certificate  -n ess --cert=... --key=...
kubectl create secret tls ess-auth-certificate    -n ess --cert=... --key=...
kubectl create secret tls ess-mrtc-certificate    -n ess --cert=... --key=...
kubectl create secret tls ess-well-known-certificate -n ess --cert=... --key=...
```

Reference each secret in the respective component's `ingress.tlsSecret` value.

---

## 6. Values File Structure

Configuration is split across multiple values files and merged at install time with `-f`. The recommended layout for this deployment is:

```
~/ess-config-values/
  hostnames.yaml        # Service hostnames (serverName + ingress hosts)
  tls.yaml              # TLS / certificate configuration
  postgresql.yaml       # External PostgreSQL credentials (if not using bundled DB)
  synapse-config.yaml   # Additional Synapse configuration
  mas-config.yaml       # Additional MAS configuration
  secure-homeserver.yaml # Synapse hardening overrides (injected via additional)
```

### Global shared settings

Labels and ingress configuration can be set globally and overridden per-component:

```yaml
labels:
  environment: production

ingress:
  className: traefik
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
```

---

## 7. Installation & Upgrades

### Install / upgrade command

```bash
helm upgrade --install \
  --namespace ess \
  ess oci://ghcr.io/element-hq/ess-helm/matrix-stack \
  -f ~/ess-config-values/hostnames.yaml \
  -f ~/ess-config-values/tls.yaml \
  -f ~/ess-config-values/synapse-config.yaml \
  -f ~/ess-config-values/mas-config.yaml \
  --wait
```

Add `-f ~/ess-config-values/postgresql.yaml` if using an external database.

> `helm upgrade --install` is idempotent — rerun it any time you change a values file. The chart's `deploymentMarkers` hook prevents dangerous state transitions (e.g., disabling a component that has live data).

### Pin a specific chart version

```bash
helm upgrade --install ... oci://ghcr.io/element-hq/ess-helm/matrix-stack --version 26.2.4
```

### Inspect available values

```bash
helm show values oci://ghcr.io/element-hq/ess-helm/matrix-stack
```

---

## 8. Component Configuration

### 8.1 Synapse

Minimal ingress configuration:

```yaml
serverName: thedigitalethos.org

synapse:
  ingress:
    host: matrix.thedigitalethos.org
```

Additional Synapse YAML is injected under `synapse.additional`. Keys are arbitrary names for the config drop-in; each entry takes either an inline `config` string or a reference to an existing Kubernetes `Secret`:

```yaml
synapse:
  additional:
    user-config.yaml:
      config: |
        federation_domain_whitelist:
          - raccoontechsupport.com
        default_federate: false
        trusted_key_servers:
          - server_name: raccoontechsupport.com
        media_retention:
          local_media_lifetime: 90d
          remote_media_lifetime: 14d
        retention:
          enabled: true
          default_policy:
            min_lifetime: 1d
            max_lifetime: 90d
```

> `max_upload_size` cannot be set via `additional`. Use `synapse.media.maxUploadSize` instead, which also adjusts the ingress annotations automatically.

To reference a pre-existing Kubernetes Secret:

```yaml
synapse:
  additional:
    my-secret-config:
      configSecret: my-secret-name
      configSecretKey: shared.yaml
```

Full Synapse configuration reference: https://element-hq.github.io/synapse/latest/usage/configuration/config_documentation.html

#### External PostgreSQL for Synapse

```yaml
synapse:
  postgres:
    host: <db-host>
    port: 5432
    user: synapse_user
    password:
      value: <password>   # or use secret/secretKey to reference a K8s Secret
    database: synapse
    sslMode: prefer
```

> **Security:** Never commit plaintext passwords to version control. Use `secret` / `secretKey` to reference a pre-existing Kubernetes `Secret` instead:
> ```yaml
> password:
>   secret: synapse-db-secret
>   secretKey: password
> ```

### 8.2 Matrix Authentication Service (MAS)

```yaml
matrixAuthenticationService:
  ingress:
    host: account.thedigitalethos.org
```

#### Token-gated registration without email verification

As used in this deployment:

```yaml
matrixAuthenticationService:
  additional:
    auth.yaml:
      config: |
        account:
          password_registration_enabled: true
          registration_token_required: true
          password_registration_email_required: false
          password_change_allowed: true
```

> **Security warning:** `password_registration_email_required: false` must only be used alongside `registration_token_required: true`. Setting it to `false` on a publicly reachable, open-registration server will make the deployment a spam relay.

#### External PostgreSQL for MAS

```yaml
matrixAuthenticationService:
  postgres:
    host: <db-host>
    port: 5432
    user: mas_user
    password:
      secret: mas-db-secret
      secretKey: password
    database: matrixauthenticationservice
    sslMode: prefer
```

Full MAS configuration reference: https://element-hq.github.io/matrix-authentication-service/reference/configuration.html

### 8.3 Element Web

```yaml
elementWeb:
  ingress:
    host: chat.thedigitalethos.org
```

Additional configuration is injected as JSON:

```yaml
elementWeb:
  additional:
    user-config.json: |
      {
        "default_theme": "dark"
      }
```

Full Element Web configuration reference: https://github.com/element-hq/element-web/blob/develop/docs/config.md

### 8.4 Element Admin

```yaml
elementAdmin:
  ingress:
    host: admin.thedigitalethos.org
```

### 8.5 Matrix RTC Backend

```yaml
matrixRTC:
  ingress:
    host: mrtc.thedigitalethos.org
```

#### IP advertisement modes

| Mode | Values |
|---|---|
| Use STUN (default) | `sfu.useStunToDiscoverPublicIP: true` |
| Manual public IP | `sfu.useStunToDiscoverPublicIP: false`, `sfu.manualIP: <ip>` |
| Use host IP | `sfu.useStunToDiscoverPublicIP: false` (no manualIP) |

Use manual IP when behind a load balancer or NAT gateway:

```yaml
matrixRTC:
  sfu:
    manualIP: "203.0.113.10"
    useStunToDiscoverPublicIP: false
```

Override STUN servers (to avoid Google's):

```yaml
matrixRTC:
  sfu:
    additional:
      stun.yaml:
        config: |
          rtc:
            stun_servers:
              - "stun.example.com:3478"
```

#### Turn-TLS (optional, for firewall traversal)

```yaml
matrixRTC:
  sfu:
    exposedServices:
      turnTLS:
        enabled: true
        domain: turn.thedigitalethos.org
        tlsSecret: ess-turn-tls-certificate
```

Also create a Traefik TCP passthrough route:

```yaml
apiVersion: traefik.io/v1alpha1
kind: IngressRouteTCP
metadata:
  name: ess-turn-tls
  namespace: ess
spec:
  entryPoints:
    - websecure
  routes:
    - match: HostSNI(`turn.thedigitalethos.org`)
      priority: 10
      services:
        - name: ess-matrix-rtc-sfu-turn-tls
          port: 31443
  tls:
    passthrough: true
```

### 8.6 Hookshot

Hookshot is disabled by default. To enable with generic webhooks:

```yaml
hookshot:
  enabled: true
  additional:
    user-config.yaml:
      config: |
        generic:
          enabled: true
          allowJsTransformationFunctions: false
          waitForComplete: true
          enableHttpGet: false
```

By default Hookshot is served behind the Synapse hostname. To give it its own domain:

```yaml
hookshot:
  ingress:
    host: hookshot.thedigitalethos.org
```

---

## 9. Synapse Hardening (secure-homeserver.yaml)

The `secure-homeserver.yaml` file in this repository contains Synapse settings for an air-gapped / closed deployment. Inject it via `synapse.additional`:

```yaml
synapse:
  additional:
    secure-homeserver.yaml:
      config: |
        # No federation
        trusted_key_servers: []
        default_federate: false
        federation_domain_whitelist: []
        allow_public_rooms_over_federation: false
        allow_public_rooms_without_auth: false
        allow_guest_access: false
        allow_profile_lookup_over_federation: false
        allow_device_name_lookup_over_federation: false

        # No third-party identity services
        trusted_third_party_id_servers: []
        enable_3pid_lookup: false
        enable_registration: false

        # No URL previews
        url_preview_enabled: false

        # Block all outbound IP ranges
        url_preview_ip_range_blacklist: ["0.0.0.0/0", "::/0"]
        federation_ip_range_blacklist: ["0.0.0.0/0", "::/0"]
        ip_range_blacklist: ["0.0.0.0/0", "::/0"]

        # Message retention (1 week)
        message_retention:
          policy: "keep_lifetime"
          lifetime: 1w

        # Disable analytics / reporting
        report_stats: false
        enable_metrics: false
        enable_server_notices: false
```

> Note: `ip_range_blacklist: ["0.0.0.0/0", "::/0"]` blocks all outbound requests from Synapse. Only apply this on a fully closed deployment with no federation or external integrations.

---

## 10. Database Configuration

### Using the bundled PostgreSQL (quick-start only)

No configuration needed. The chart deploys and wires everything automatically. Data persists in a `PersistentVolumeClaim` that survives `helm uninstall` by default.

To change the persistence policy:

```yaml
postgres:
  storage:
    resourcePolicy: delete   # default is "keep"
```

### External PostgreSQL (recommended for production)

Provision two separate databases — one for Synapse, one for MAS. They must not share a database instance database (they can be on the same PostgreSQL server in separate databases).

```yaml
postgres:
  enabled: false

synapse:
  postgres:
    host: db.internal
    port: 5432
    user: synapse_user
    password:
      secret: synapse-db-credentials
      secretKey: password
    database: synapse
    sslMode: require

matrixAuthenticationService:
  postgres:
    host: db.internal
    port: 5432
    user: mas_user
    password:
      secret: mas-db-credentials
      secretKey: password
    database: matrixauthenticationservice
    sslMode: require
```

Setup guides:
- Synapse DB: https://element-hq.github.io/synapse/latest/postgres.html
- MAS DB: https://element-hq.github.io/matrix-authentication-service/setup/database.html

### Storage path (K3s)

K3s stores persistent volumes at `/var/lib/rancher/k3s/storage/` by default. To relocate it, reinstall K3s with:

```bash
curl -sfL https://get.k3s.io | sh -s - --default-local-storage-path /mnt/data/k3s
```

---

## 11. User Management

### Create the first admin user

Registration is disabled by default. Create the initial user via `mas-cli` in the MAS pod:

```bash
kubectl exec -n ess -it deploy/ess-matrix-authentication-service -- \
  mas-cli manage register-user
```

Follow the interactive prompts to set a username and password.

Non-interactive equivalent:

```bash
kubectl exec -n ess -it deploy/ess-matrix-authentication-service -- \
  mas-cli manage register-user --yes alice
```

### Create a registration token (invite-only registration)

With `registration_token_required: true` in MAS, users need a token to register. Generate one:

```bash
kubectl exec -n ess -it deploy/ess-matrix-authentication-service -- \
  mas-cli manage create-registration-token
```

### Allow open registration with SMTP

To allow self-service registration with email verification, configure SMTP in MAS:

```yaml
matrixAuthenticationService:
  additional:
    smtp.yaml:
      config: |
        email:
          transport: smtp
          hostname: smtp.example.com
          port: 587
          username: no-reply@thedigitalethos.org
          password: <smtp-password>
          from: '"Matrix" <no-reply@thedigitalethos.org>'
```

---

## 12. Maintenance

### 12.1 Upgrading

1. Review `CHANGELOG.md` in the `ess-helm-reference` directory for breaking changes.
2. Adjust values files if required.
3. Re-run the `helm upgrade --install` command with all your values files.

The `deploymentMarkers` ConfigMap protects against invalid state transitions during upgrades. Do not disable it unless you understand the implications.

### 12.2 Backup

Back up these four things before any major change:

**1. Stop workloads**

```bash
kubectl scale sts -l "app.kubernetes.io/component=matrix-server" -n ess --replicas=0
kubectl scale deploy -l "app.kubernetes.io/component=matrix-authentication" -n ess --replicas=0
```

**2. Dump the database**

```bash
# Bundled PostgreSQL
kubectl exec --namespace ess -it sts/ess-postgres -- pg_dumpall -U postgres > dump.sql

# External PostgreSQL — use your standard pg_dumpall / pg_dump process
```

**3. Export generated secrets**

```bash
kubectl get secrets \
  -l "app.kubernetes.io/managed-by=matrix-tools-init-secrets" \
  -n ess -o yaml > secrets.yaml
```

**4. Export deployment markers**

```bash
kubectl get configmap \
  -l "app.kubernetes.io/managed-by=matrix-tools-deployment-markers" \
  -n ess -o yaml > configmaps.yaml
```

**5. Back up Synapse media**

```bash
# Find the PV mount path on K3s
kubectl get pv -n ess -o yaml | grep synapse-media

# Copy media files off the node (adjust path as needed)
rsync -av /var/lib/rancher/k3s/storage/<synapse-media-pv>/ /backup/synapse-media/
```

**6. Restart workloads**

```bash
helm upgrade --install --namespace ess ess oci://ghcr.io/element-hq/ess-helm/matrix-stack \
  -f ~/ess-config-values/hostnames.yaml \
  -f ~/ess-config-values/tls.yaml \
  --wait
```

### 12.3 Restore

```bash
# 1. Recreate namespace and restore state objects
kubectl create ns ess
kubectl -n ess apply -f secrets.yaml
kubectl -n ess apply -f configmaps.yaml

# 2. Redeploy the chart (brings up PostgreSQL and Synapse pods)
helm upgrade --install --namespace ess ess oci://ghcr.io/element-hq/ess-helm/matrix-stack \
  -f ~/ess-config-values/hostnames.yaml \
  -f ~/ess-config-values/tls.yaml \
  --wait

# 3. Stop workloads before restoring data
kubectl scale sts -l "app.kubernetes.io/component=matrix-server" -n ess --replicas=0
kubectl scale deploy -l "app.kubernetes.io/component=matrix-authentication" -n ess --replicas=0

# 4. Drop newly created databases and restore from dump
kubectl exec -n ess sts/ess-postgres -- psql -U postgres -c 'DROP DATABASE matrixauthenticationservice'
kubectl exec -n ess sts/ess-postgres -- psql -U postgres -c 'DROP DATABASE synapse'
kubectl exec -n ess sts/ess-postgres -- psql -U postgres -c 'DROP ROLE synapse_user'
kubectl exec -n ess sts/ess-postgres -- psql -U postgres -c 'DROP ROLE matrixauthenticationservice_user'
kubectl cp dump.sql ess-postgres-0:/tmp -n ess
kubectl exec -n ess sts/ess-postgres -- bash -c "psql -U postgres -d postgres < /tmp/dump.sql"

# 5. Restore media files
kubectl get pv -n ess -o yaml | grep synapse-media   # find new PV path
# Copy files to the new path (adjust as needed)
cp -r /backup/synapse-media/. /var/lib/rancher/k3s/storage/<new-synapse-media-pv>/

# 6. Restart workloads
helm upgrade --install --namespace ess ess oci://ghcr.io/element-hq/ess-helm/matrix-stack \
  -f ~/ess-config-values/hostnames.yaml \
  --wait
```

---

## 13. Troubleshooting

### Check pod status

```bash
kubectl get pods -n ess
kubectl describe pod <pod-name> -n ess
kubectl logs -n ess deploy/ess-synapse
kubectl logs -n ess deploy/ess-matrix-authentication-service
```

### Useful cluster UIs

- **k9s** (TUI): `brew install k9s` / `apt install k9s`
- **Lens** (Electron GUI): https://k8slens.dev/

### Verify federation

```bash
curl -s https://thedigitalethos.org/.well-known/matrix/server | jq
curl -s https://thedigitalethos.org/.well-known/matrix/client | jq
```

Use https://federationtester.matrix.org/ for external validation.

### Matrix RTC: `MISSING_MATRIX_RTC_FOCUS`

```bash
# Check well-known returns rtc_foci
curl -s https://thedigitalethos.org/.well-known/matrix/client | jq '."org.matrix.msc4143.rtc_foci"'

# Check SFU responds
curl -v https://mrtc.thedigitalethos.org/sfu/get   # expect HTTP 405
```

### Matrix RTC: `Failed to look up user info`

The RTC authoriser cannot reach Synapse federation endpoints from inside the cluster. Add `hostAliases`:

```yaml
matrixRTC:
  hostAliases:
    - hostnames:
        - thedigitalethos.org
        - mrtc.thedigitalethos.org
        - matrix.thedigitalethos.org
      ip: '<clusterIP of your ingress controller service>'
```

Get the cluster IP with:

```bash
kubectl get svc -n kube-system | grep traefik
```

### Matrix RTC SFU in `CrashLoopBackOff`

The SFU cannot resolve its public IP via STUN. Options:

```yaml
# Option 1: Set a manual IP
matrixRTC:
  sfu:
    useStunToDiscoverPublicIP: false
    manualIP: "203.0.113.10"

# Option 2: Change STUN servers
matrixRTC:
  sfu:
    additional:
      stun.yaml:
        config: |
          rtc:
            stun_servers:
              - "stun.cloudflare.com:3478"
```

### Test RTC WebRTC ports

```bash
nc -vnzu <server-ip> 30882   # UDP
nc -vnz  <server-ip> 30881   # TCP
```

### IPv6 errors on single-stack IPv4 clusters

```yaml
networking:
  ipFamily: ipv4
```

### Monitoring

If Prometheus Operator or VictoriaMetrics Operator is installed, `ServiceMonitor` resources are created automatically and metrics are scraped without additional configuration.

---

## 14. Uninstalling

```bash
helm uninstall ess -n ess

# Remove chart-managed objects that persist by default
kubectl delete secrets/ess-generated -n ess
kubectl delete configmap/ess-deployment-markers -n ess
kubectl delete pvc/ess-synapse-media -n ess
kubectl delete pvc/ess-postgres-data -n ess
```

Or remove everything at once:

```bash
kubectl delete namespace ess
```

Remove other stack components:

```bash
helm uninstall cert-manager -n cert-manager

# Remove Helm
rm -rf /usr/local/bin/helm $HOME/.cache/helm $HOME/.config/helm $HOME/.local/share/helm

# Remove K3s
/usr/local/bin/k3s-uninstall.sh

# Remove config
rm -rf ~/ess-config-values ~/.kube
```

---

## Security Notes

- The file `# Synapse settings.yml` in this repository contains a **plaintext PostgreSQL password**. Before using it, migrate that credential to a Kubernetes `Secret` and reference it with `secret` / `secretKey` in your values. Never commit plaintext credentials.
- The `secure-homeserver.yaml` file enforces a fully closed deployment: no federation, no URL previews, no external identity servers, and a one-week message retention policy. Review each setting before loosening restrictions.
- Synapse's signing key is security-sensitive. If auto-generated by the chart (`initSecrets.enabled: true`), back it up immediately and store it in a Secrets manager. See the `CVE-2026-24044` remediation steps in the maintenance docs if you need to rotate it.
