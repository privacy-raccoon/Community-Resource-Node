# CloudNativePG + Victoria Metrics for Element ESS

## Current ESS Postgres Setup

The `matrix-stack` Helm chart ships with `postgres.enabled: true` by default — a single
unmanaged `postgres` container (docker.io/postgres) running as a StatefulSet with a
`prometheuscommunity/postgres-exporter` sidecar. It has no automatic failover, no
operator-managed backups, and no native operator integration. It is fine for getting
started, but you are responsible for everything: upgrades, backup jobs, recovery, scaling.

ESS also exposes external postgres hooks in the Helm values:

```yaml
synapse:
  postgres:
    host:
    port: 5432
    user:
    database:
    sslMode: prefer
    password:
      secret: <secret-name>
      secretKey: <key-in-secret>

matrixAuthenticationService:
  postgres:
    host: ...
    # same fields
```

When these are set and `postgres.enabled: false`, ESS points both Synapse and
Matrix Authentication Service (MAS) at whatever server you specify. This is the
integration point for CloudNativePG.

---

## What CloudNativePG (CNPG) Gives You

| Feature | Built-in ESS Postgres | CNPG Cluster |
|---|---|---|
| Automatic primary election | No | Yes |
| Streaming replication | No | Yes (1-click) |
| Managed backups to S3/GCS/Azure | No | Yes |
| Minor version upgrades | Manual | Operator-managed |
| Prometheus metrics (native) | postgres-exporter sidecar | Built-in (PodMonitor) |
| Multiple databases / roles | Manual SQL | Declarative (`managed`) |
| Connection pooling (PgBouncer) | No | Pooler CRD |

---

## Step 1 — Install CloudNativePG Operator

```bash
helm repo add cnpg https://cloudnative-pg.github.io/charts
helm repo update

helm upgrade --install cnpg cnpg/cloudnative-pg \
  --namespace cnpg-system \
  --create-namespace \
  --version "0.27.1"   # pin to a known good version
```

Verify:
```bash
kubectl get pods -n cnpg-system
kubectl get crd clusters.postgresql.cnpg.io
```

---

## Step 2 — Create the CNPG Clusters

This deployment uses **two separate clusters** — one for Synapse and one for
Matrix Authentication Service (MAS). Each gets its own PVC and its own primary
service. The full manifest is `cnpg-cluster.yaml` in the same directory as this
guide. The relevant structure is shown below.

```yaml
---
# Synapse cluster — service created: synapse-postgres-rw
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: synapse-postgres
  namespace: ess
spec:
  instances: 1                 # increase to 3 for HA with auto-failover

  bootstrap:
    initdb:
      database: synapse
      owner: synapse
      secret:
        name: synapse-db-credentials   # pre-created secret (see Step 3)

  postgresql:
    parameters:
      max_connections: "200"
      shared_buffers: "256MB"
      effective_cache_size: "768MB"
      maintenance_work_mem: "64MB"
      checkpoint_completion_target: "0.9"
      wal_buffers: "16MB"
      default_statistics_target: "100"

  storage:
    size: 10Gi
    # storageClass: ""         # uncomment and set if needed

---
# MAS cluster — service created: mas-postgres-rw
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: mas-postgres
  namespace: ess
spec:
  instances: 1                 # increase to 3 for HA

  bootstrap:
    initdb:
      database: mas
      owner: mas
      secret:
        name: mas-db-credentials       # pre-created secret (see Step 3)

  storage:
    size: 5Gi
    # storageClass: ""         # uncomment and set if needed

---
# VMPodScrape for synapse-postgres — VictoriaMetrics native scrape target.
# enablePodMonitor is deprecated in CNPG 1.28+. PodMonitor (monitoring.coreos.com/v1)
# requires the Prometheus Operator CRDs, which vmks does not install.
# VMPodScrape is the correct resource when using vmks without Prometheus Operator.
apiVersion: operator.victoriametrics.com/v1beta1
kind: VMPodScrape
metadata:
  name: synapse-postgres
  namespace: ess
spec:
  selector:
    matchLabels:
      cnpg.io/cluster: synapse-postgres
  podMetricsEndpoints:
    - port: metrics

---
# VMPodScrape for mas-postgres
apiVersion: operator.victoriametrics.com/v1beta1
kind: VMPodScrape
metadata:
  name: mas-postgres
  namespace: ess
spec:
  selector:
    matchLabels:
      cnpg.io/cluster: mas-postgres
  podMetricsEndpoints:
    - port: metrics
```

Apply:
```bash
kubectl apply -f cnpg-cluster.yaml -n ess

# Wait for both clusters to be Ready before deploying ESS
kubectl wait --for=condition=Ready cluster/synapse-postgres -n ess --timeout=300s
kubectl wait --for=condition=Ready cluster/mas-postgres -n ess --timeout=300s
```

**Note on `instances: 1` vs `instances: 3`**

With `instances: 1` there is no failover. If the pod is rescheduled you lose
write access until it restarts. Set `instances: 3` when you want automatic
leader election and zero-downtime pod restarts.

---

## Step 3 — Pre-create the Database Credential Secrets

CNPG reads these secrets during cluster bootstrap. They must exist before
`kubectl apply -f cnpg-cluster.yaml`. The `username` and `password` keys are
required. These secrets are also referenced directly by the ESS Helm chart in
Step 4, so there is no need to manage a separate set of secrets.

```bash
# Synapse cluster credentials
kubectl create secret generic synapse-db-credentials \
  --namespace ess \
  --from-literal=username=synapse \
  --from-literal=password="$(openssl rand -base64 32)"

# MAS cluster credentials
kubectl create secret generic mas-db-credentials \
  --namespace ess \
  --from-literal=username=mas \
  --from-literal=password="$(openssl rand -base64 32)"
```

To retrieve the passwords later (needed for Step 4 verification or recovery):
```bash
kubectl get secret synapse-db-credentials -n ess -o jsonpath='{.data.password}' | base64 -d
kubectl get secret mas-db-credentials -n ess -o jsonpath='{.data.password}' | base64 -d
```

---

## Step 4 — Disable Built-in ESS Postgres and Point at CNPG

Both CNPG clusters must be in `Ready` state (Step 2) before running this upgrade.

Add a new values override file `ess-external-postgres.yaml` alongside `ess-config.yml`:

```yaml
# Disable the built-in single-container postgres
postgres:
  enabled: false

synapse:
  postgres:
    host: synapse-postgres-rw   # primary service for the synapse-postgres cluster
    port: 5432
    user: synapse
    database: synapse
    sslMode: require
    password:
      secret: synapse-db-credentials   # secret created in Step 3
      secretKey: password

matrixAuthenticationService:
  postgres:
    host: mas-postgres-rw       # primary service for the mas-postgres cluster
    port: 5432
    user: mas
    database: mas
    sslMode: require
    password:
      secret: mas-db-credentials       # secret created in Step 3
      secretKey: password
```

Apply during your next Helm upgrade. Pass both value files — `ess-config.yml`
for site-specific settings and `ess-external-postgres.yaml` to switch the
database backend:

```bash
helm upgrade ess oci://ghcr.io/element-hq/ess-helm/matrix-stack \
  --namespace ess \
  -f ess-config.yml \
  -f ess-external-postgres.yaml
```

Verify Synapse and MAS come up cleanly:
```bash
kubectl get pods -n ess
kubectl logs -n ess -l app.kubernetes.io/name=synapse --tail=50
kubectl logs -n ess -l app.kubernetes.io/name=matrix-authentication-service --tail=50
```

---

## Step 5 — Monitor with VictoriaMetrics

CNPG 1.28+ deprecates the `enablePodMonitor` field on the Cluster CRD.
`PodMonitor` (`monitoring.coreos.com/v1`) also requires the Prometheus Operator
CRDs, which vmks does not install. The correct resource is `VMPodScrape`
(`operator.victoriametrics.com/v1beta1`) — VictoriaMetrics' native equivalent.

The two `VMPodScrape` resources are defined directly in `cnpg-cluster.yaml`
(applied in Step 2) and select cluster pods by the `cnpg.io/cluster` label.
The vmks operator picks them up automatically — no additional configuration
is required.

Verify both VMPodScrapes were created:
```bash
kubectl get vmpodscrape -n ess
```

You should see one entry per cluster (`synapse-postgres` and `mas-postgres`).

### Grafana Dashboard

CNPG ships a pre-built Grafana dashboard. The dashboard is sourced from a
separate Helm dependency when `monitoring.grafanaDashboard.create: true` is set.
To deploy it into the `vmks` namespace so the Grafana sidecar picks it up, add
this to your `cnpg-operator-values.yaml`:

```yaml
monitoring:
  grafanaDashboard:
    create: true
    namespace: vmks       # namespace where victoria-metrics-k8s-stack is running
    labels:
      grafana_dashboard: "1"   # verify this matches your vmks Grafana sidecar label
```

Verify the label your vmks Grafana sidecar watches for:
```bash
helm get values victoria-metrics-k8s-stack -n vmks | grep -A5 sidecar
```

Apply:
```bash
helm upgrade cnpg cnpg/cloudnative-pg \
  --namespace cnpg-system \
  -f cnpg-operator-values.yaml
```

Confirm the ConfigMap landed in the vmks namespace:
```bash
kubectl get configmap cnpg-grafana-dashboard -n vmks
kubectl logs -n vmks -l app.kubernetes.io/name=grafana -c grafana-sc-dashboard | grep cnpg
```

The dashboard will cover metrics from both the `synapse-postgres` and
`mas-postgres` clusters, selectable by the cluster label in Grafana.

---

## Step 6 — Optional: PgBouncer Connection Pooler

Synapse opens many short-lived connections. For under 1000 users you probably
won't need this, but if you see connection exhaustion:

```yaml
# postgres/cnpg-pooler.yaml
apiVersion: postgresql.cnpg.io/v1
kind: Pooler
metadata:
  name: ess-postgres-pooler
  namespace: ess
spec:
  cluster:
    name: ess-postgres
  instances: 1
  type: rw
  pgbouncer:
    poolMode: session
    parameters:
      max_client_conn: "400"
      default_pool_size: "25"
```

Then change `host: ess-postgres-rw` to `host: ess-postgres-pooler` in the ESS
values. PgBouncer will multiplex Synapse's connections down to 25 server-side.

---

## Step 7 — Scheduled Backups

### CNPG ScheduledBackup CRD (built-in, operator-managed)

`ScheduledBackup` is CNPG's own scheduling primitive — it uses a standard cron
expression and is managed by the operator, not by Kubernetes' CronJob controller.
It requires either a barman object store or a CSI driver with volume snapshot support.

Create one `ScheduledBackup` per cluster:

```yaml
# postgres/scheduled-backup.yaml
---
apiVersion: postgresql.cnpg.io/v1
kind: ScheduledBackup
metadata:
  name: synapse-daily-backup
  namespace: ess
spec:
  schedule: "0 0 2 * * *"         # 2am daily (6-field: seconds minutes hours dom month dow)
  backupOwnerReference: self
  cluster:
    name: synapse-postgres
  method: volumeSnapshot          # or: barmanObjectStore (requires S3/GCS/Azure config)

---
apiVersion: postgresql.cnpg.io/v1
kind: ScheduledBackup
metadata:
  name: mas-daily-backup
  namespace: ess
spec:
  schedule: "0 30 2 * * *"        # 2:30am daily, offset from synapse backup
  backupOwnerReference: self
  cluster:
    name: mas-postgres
  method: volumeSnapshot          # or: barmanObjectStore
```

```bash
kubectl apply -f postgres/scheduled-backup.yaml

# Check scheduled backup status for both clusters
kubectl get scheduledbackup -n ess

# List completed backups
kubectl get backup -n ess
```

**Supported backup targets:**

| Method | Providers |
|---|---|
| `barmanObjectStore` | S3 or S3-compatible (e.g. MinIO), Microsoft Azure Blob Storage, Google Cloud Storage |
| `volumeSnapshot` | Snapshot-capable CSI driver |

---

## Migration from Built-in ESS Postgres to CNPG

If you already have data in the built-in ESS postgres pod, migrate it before
switching ESS to use CNPG. The built-in postgres runs as a StatefulSet; the pod
is typically named `<release>-postgres-0` (e.g. `ess-postgres-0` if your Helm
release is named `ess`).

```bash
# 1. Scale Synapse + MAS to 0 to stop all writes
kubectl scale deployment -n ess --replicas=0 -l app.kubernetes.io/part-of=matrix-stack

# 2. Dump each database from the built-in postgres pod
kubectl exec -n ess ess-postgres-0 -- \
  pg_dump -U postgres synapse > synapse-backup.sql

kubectl exec -n ess ess-postgres-0 -- \
  pg_dump -U postgres mas > mas-backup.sql

# 3. Deploy the CNPG clusters and wait for both to be Ready (Step 2)
kubectl apply -f cnpg-cluster.yaml -n ess
kubectl wait --for=condition=Ready cluster/synapse-postgres -n ess --timeout=300s
kubectl wait --for=condition=Ready cluster/mas-postgres -n ess --timeout=300s

# 4. Restore into each CNPG cluster using the superuser
#    The superuser secret is named <cluster>-superuser
kubectl exec -i -n ess synapse-postgres-1 -- \
  psql -U postgres synapse < synapse-backup.sql

kubectl exec -i -n ess mas-postgres-1 -- \
  psql -U postgres mas < mas-backup.sql

# 5. Apply the ESS override and upgrade Helm (Step 4)
helm upgrade ess oci://ghcr.io/element-hq/ess-helm/matrix-stack \
  --namespace ess \
  -f ess-config.yml \
  -f ess-external-postgres.yaml

# 6. Scale Synapse + MAS back up
kubectl scale deployment -n ess --replicas=1 -l app.kubernetes.io/part-of=matrix-stack
```

---

## Backup Configuration Note

CNPG implements disaster recovery via [Barman](https://pgbarman.org/). Barman
performs backups of the cluster filesystem base backup and WALs. The supported
object store providers are S3 or S3-compatible stores (like MinIO), Microsoft Azure
Blob Storage, and Google Cloud Storage. The retention policy defaults to `30d`.

---

## Is Postgres-in-Kubernetes Fine for Under 1000 Users?

**Yes, without reservation.** Here is why:

### Workload characteristics at that scale

A Matrix homeserver with 1000 users generates roughly:

- 5–20 concurrent DB connections at peak
- A few hundred messages per hour — a low-throughput OLTP workload
- A `synapse` database that grows at roughly 1–5 GB/year depending on media policy
  (your config already enforces 90-day local and 14-day remote media retention,
  which keeps this bounded)
- No read-scaling requirements — a single Postgres primary handles this comfortably

The built-in ESS `postgres` pod on a 2-core node will not be the bottleneck. CPU
and RAM on the Synapse workers will saturate long before Postgres does.

### What the built-in pod lacks vs. what matters for 1000 users

| Concern | Matters at <1000 users? |
|---|---|
| Automatic failover | Only if you need near-zero downtime SLA |
| Read replicas | No — one primary is plenty |
| WAL archiving backups | Yes — but a daily `pg_dump` CronJob is sufficient |
| Connection pooling | Unlikely — you'd need 300+ concurrent connections |
| Operator-managed minor upgrades | Nice to have, not required |

### Honest recommendation

Use the **built-in postgres pod** until you have a clear reason not to. Add a
`CronJob` that runs `pg_dump` nightly and stores it in a PVC or object store. That
gives you point-in-time recovery without the operational overhead of CNPG.

Migrate to CNPG when any of these become true:

- You need automatic failover (no manual intervention after a node failure)
- Your team is comfortable operating Kubernetes operators
- You want incremental WAL-based backups with fast PITR
- You plan to grow beyond ~2000 users and want a clean upgrade path

The CNPG setup described above is correct and production-quality — it is just more
moving parts than a homeserver at this scale requires today.
