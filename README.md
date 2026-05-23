# Cluster Chronicles

> **Note on CI/CD:** The pipeline lives in `.github/workflows/` and uses GitHub Actions. The Gitea repo is the submission copy — the live CI/CD runs from [GitHub](https://github.com/RasmusJoenurm/cluster-chronicles). If you want to run the pipeline yourself, fork the GitHub repo, add the required secrets (see [CI/CD Pipeline](#cicd-pipeline) below), and pushes to `main` will trigger builds automatically.

A full-stack Go + React application deployed on Azure Kubernetes Service (AKS) using a complete GitOps workflow. The project covers the full DevOps lifecycle — infrastructure as code, CI/CD, secret management, observability (metrics + logs + alerting), and horizontal scaling.

Fair warning: there is quite a lot moving here. The setup is absolutely doable but it does require several tools installed, an Azure subscription, a Docker Hub account, and a bit of patience on the first run. Once it's up, everything is automated from that point on.

---

## What's in here

| Layer | Technology |
|---|---|
| Application | Go (Fiber) backend, React frontend, PostgreSQL |
| Container registry | Docker Hub |
| Infrastructure | Azure AKS (single node), Azure PostgreSQL Flexible Server, Terraform |
| GitOps / CD | ArgoCD + ArgoCD Image Updater |
| CI | GitHub Actions |
| Secret management | HCP Vault + External Secrets Operator |
| Metrics | Prometheus + Grafana (kube-prometheus-stack) |
| Logging | Elasticsearch + Filebeat + Logstash + Kibana (EFK) |
| Log streaming | Loki + Promtail |
| Alerting | Prometheus Alertmanager → Discord |
| Log pattern alerts | Logstash → Discord |
| Ingress | ingress-nginx (LoadBalancer on AKS) |

---

## Architecture overview

```
GitHub Actions (CI)
  │  build + push images → Docker Hub
  │  update image tags in values-dev.yaml → git push
  ▼
ArgoCD (GitOps)
  │  watches this repo, syncs Helm charts to cluster
  │  Image Updater watches Docker Hub for new tags
  ▼
AKS Cluster
  ├── app-dev / app-staging / app-prod  (frontend + backend deployments)
  ├── monitoring  (Prometheus, Grafana, Alertmanager, Loki)
  ├── elastic     (Elasticsearch, Kibana, Logstash, Filebeat, ES exporter)
  ├── external-secrets  (External Secrets Operator)
  ├── ingress-nginx     (ingress controller, LoadBalancer)
  └── argocd

Metrics flow:   backend /api/prom_metrics → ServiceMonitor → Prometheus → Grafana
Logging flow:   pod stdout → Filebeat → Logstash → Elasticsearch → Kibana
                                      └→ Discord (on ERROR/Exception/5xx patterns)
Alerting flow:  Prometheus rules → Alertmanager → Discord
Secret flow:    HCP Vault → ExternalSecrets → K8s Secret → pod env vars
```

---

## Prerequisites

- [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli) — logged in with `az login`
- [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.5
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [ArgoCD CLI](https://argo-cd.readthedocs.io/en/stable/cli_installation/)
- [Helm](https://helm.sh/docs/intro/install/) >= 3
- Docker Hub account (credentials stored as GitHub Actions secrets)
- GitHub repo (this one) with Actions enabled
- Discord webhook URL for alerts
- HCP Vault instance with ngrok tunnel running locally (for ExternalSecrets)

---

## Setup

### 1. Terraform — provision infrastructure

The Terraform config lives in `azure-k3s-cluster/`. It provisions: AKS cluster, Azure PostgreSQL Flexible Server (dev + prod), storage account for logs, and deploys ArgoCD via Helm.

```bash
cd azure-k3s-cluster

# Copy the backend config example and fill in your Azure storage details
cp backend.hcl.example backend.hcl

terraform init -backend-config=backend.hcl
terraform apply -var="discord_webhook_url=<your-discord-webhook-url>"
```

This takes around 10–15 minutes. Go make a coffee.

### 2. Get kubeconfig

```bash
az aks get-credentials --resource-group rg-aware-moray --name cluster-maximum-snail --overwrite-existing
kubectl get nodes
```

Wait until the node shows `Ready` before proceeding.

### 3. Connect to ArgoCD

ArgoCD runs as ClusterIP (no external LoadBalancer), so you need a port-forward:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443 &

argocd login localhost:8080 --insecure \
  --username admin \
  --password "$(kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath='{.data.password}' | base64 -d)"
```

### 4. One-time secrets

These secrets are never committed to git. They persist through cluster stop/start cycles — you only need to create them once per fresh cluster.

**Check what's already there:**
```bash
kubectl get secret grafana-admin-secret -n monitoring 2>/dev/null && echo "EXISTS" || echo "MISSING"
kubectl get secret elastic-credentials -n elastic 2>/dev/null && echo "EXISTS" || echo "MISSING"
kubectl get secret alertmanager-discord-config -n monitoring 2>/dev/null && echo "EXISTS" || echo "MISSING"
kubectl get secret vault-token -n external-secrets 2>/dev/null && echo "EXISTS" || echo "MISSING"
```

**Grafana admin password:**
```bash
kubectl create secret generic grafana-admin-secret \
  --from-literal=admin-user=admin \
  --from-literal=admin-password=<your-grafana-password> \
  -n monitoring
```

**Elasticsearch credentials** (wait until the ES pod is Running first):
```bash
ELASTIC_PASSWORD=$(kubectl get secret elasticsearch-master-credentials -n elastic \
  -o jsonpath='{.data.password}' | base64 -d)

kubectl create secret generic elastic-credentials \
  --from-literal=username=elastic \
  --from-literal=password="$ELASTIC_PASSWORD" \
  -n elastic
```

**Alertmanager Discord config:**
```bash
# First create the logstash webhook secret (used by both Logstash and Alertmanager):
kubectl create secret generic logstash-alert-webhook -n elastic \
  --from-literal=url="<your-discord-webhook-url>"

# Then generate the full Alertmanager config secret:
bash scripts/create-alertmanager-secret.sh
```

**Vault token** (for ExternalSecrets to pull app credentials from HCP Vault):
```bash
kubectl create secret generic vault-token \
  --from-literal=vault-token=<your-hcp-vault-token> \
  -n external-secrets
```

Before this works, make sure your ngrok tunnel is running and the Vault paths are populated — see [Secret Management](#secret-management) below.

**Fix Elasticsearch single-node index replicas** (single-node clusters go yellow otherwise — the readiness probe requires green):
```bash
kubectl exec -n elastic elasticsearch-master-0 -- curl -sk \
  -u "elastic:$ELASTIC_PASSWORD" \
  -X PUT "https://localhost:9200/*/_settings" \
  -H "Content-Type: application/json" \
  -d '{"index.number_of_replicas":0}'
```

### 5. Bootstrap ArgoCD apps

```bash
argocd app sync argocd-bootstrap
sleep 30
argocd app sync kube-prometheus-stack
argocd app sync kibana monitoring-addons elasticsearch-exporter
```

After this, ArgoCD auto-sync takes over. All apps should be `Synced + Healthy` within a few minutes.

```bash
argocd app list
```

### 6. Update Ingress hostname (optional but recommended)

Once the ingress-nginx controller is up, grab its LoadBalancer IP and update `values-prod.yaml`:

```bash
kubectl get svc ingress-nginx-controller -n ingress-nginx
```

Then in `azure-k3s-cluster/myapp/values-prod.yaml`, replace the empty host with:
```yaml
- host: "myapp.<INGRESS_IP>.nip.io"
```

Without this, the Ingress matches all traffic by hostname — it still works, just without a clean URL.

---

## Accessing the tools

All tooling runs as ClusterIP. Use port-forwards to access them locally.

**Grafana** (metrics dashboards):
```bash
kubectl port-forward svc/kube-prometheus-stack-grafana 3000:80 -n monitoring
# http://localhost:3000
# Credentials: admin / <password from grafana-admin-secret>
```

Three dashboards are pre-loaded: Cluster Performance, Pod and Container, Application Performance.

**Prometheus** (raw metrics + alert rules):
```bash
kubectl port-forward svc/kube-prometheus-stack-prometheus 9090:9090 -n monitoring
# http://localhost:9090
# Alert rules: http://localhost:9090/alerts
```

**Kibana** (log dashboards):
```bash
kubectl port-forward svc/kibana-kibana 5601:5601 -n elastic
# http://localhost:5601  ← note: HTTP not HTTPS (Kibana 8.x serves HTTP on 5601)
# Credentials: elastic / <password from elasticsearch-master-credentials secret>
```

Three dashboards are imported automatically on first sync: Cluster Logs, Application Logs, Pod and Container Logs.

> **Note on Kibana auto-sync:** Kibana does not have automated ArgoCD sync enabled. This is intentional — the Kibana 8.5.1 Helm chart has a known bug where the pre-install hook returns 409 on every re-sync, breaking the deployment. If you ever need to redeploy Kibana manually: `argocd app sync kibana --force`.

**ArgoCD UI:**
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443 &
# https://localhost:8080
```

---

## Alert rules

### Mandatory

| Alert | Condition | Severity |
|---|---|---|
| `NodeCPUHighUsage` | Node CPU > 80% for 5 min | critical |
| `NodeDiskLow` | Node disk available < 20% | critical |
| `NodeMemoryHighUsage` | Node memory > 90% for 5 min | critical |
| `ContainerRestartingFrequently` | Container restarts > 3 in 15 min | warning |
| `ContainerMemoryLimitHigh` | Container memory > 80% of limit for 5 min | warning |
| `InstanceDown` | Any scrape target unreachable for 1 min | critical |
| `ElasticsearchClusterNotHealthy` | ES cluster status yellow or red for 5 min | critical |
| `PodStuckPending` | Pod in Pending state for > 5 min | warning |
| `FilebeatDown` | Filebeat DaemonSet has 0 ready pods for 2 min | warning |
| `FilebeatDegraded` | Filebeat has fewer ready pods than desired for 5 min | warning |

### Advanced

| Alert | Condition |
|---|---|
| `BackendHighLatencyP95` | Backend p95 latency > 1s for 5 min |
| `BackendErrorRateHigh` | Backend 5xx error rate > 5% for 3 min |
| `PodMemoryPressureAndRestarts` | Memory > 85% of limit AND > 2 restarts in 10 min |
| `SustainedPodCPUHigh` | Pod CPU > 0.8 cores for 10 min |

All alerts route to Discord via Alertmanager. Critical and warning channels are separate receivers. Additionally, Logstash fires Discord notifications directly when log lines match ERROR, Exception, CRITICAL, or HTTP 5xx patterns.

---

## CI/CD pipeline

Push to `main` triggers the GitHub Actions workflow (`.github/workflows/gitops-cicd.yaml`):

1. **Build and push** — builds frontend and backend Docker images, tags them `1.0.<run_number>`, pushes to Docker Hub
2. **Update dev** — commits the new image tags to `values-dev.yaml`, pushes to git
3. **Deploy dev** — ArgoCD CLI syncs `myapp-dev`, waits for healthy. Rolls back automatically on failure.
4. **Promote to prod** *(requires manual approval in GitHub Environments)* — updates `values-prod.yaml` with the same tag
5. **Deploy prod** — ArgoCD syncs `myapp-prod`, waits for healthy. Rolls back on failure.

ArgoCD Image Updater also watches Docker Hub independently and can update image tags in `values-dev.yaml` directly without a CI run.

**GitHub Actions secrets required:**

| Secret | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub login |
| `DOCKERHUB_TOKEN` | Docker Hub push token |
| `ARGOCD_SERVER` | ArgoCD server address (IP:port) |
| `ARGOCD_AUTH_TOKEN` | ArgoCD admin password |

---

## Secret management

App credentials (database host, username, password, JWT signing key) are never stored in git. The flow is:

```
HCP Vault (source of truth)
  └── External Secrets Operator (syncs on 1h interval)
        └── Kubernetes Secret (app-db-credentials)
              └── Pod env vars (POSTGRES_SERVER_HOST, POSTGRES_PASSWORD, JWT_KEY, ...)
```

Vault paths follow this structure per environment:

| Environment | Database secrets | App secrets |
|---|---|---|
| dev | `secret/data/myapp-dev/database` | `secret/data/myapp-dev/app` |
| staging | `secret/data/myapp-staging/database` | `secret/data/myapp-staging/app` |
| prod | `secret/data/myapp-prod/database` | `secret/data/myapp-prod/app` |

Each `database` path should contain keys: `host`, `port`, `database`, `username`, `password`. Each `app` path should contain: `jwt_key`.

The ClusterSecretStore (`azure-k3s-cluster/manifests/argocd/vault-clustersecretstore.yaml`) connects to Vault via an ngrok tunnel. The tunnel must be running locally whenever the cluster is active and needs to refresh secrets. The Vault token is stored in a K8s secret (`vault-token` in `external-secrets` namespace) — see setup step 4.

To rotate a secret: update the value in Vault. The ExternalSecret will pick up the change within the refresh interval (1 hour), or you can force it:
```bash
kubectl annotate externalsecret app-db-credentials -n app-prod \
  force-sync=$(date +%s) --overwrite
```

---

## Persistent storage

The app Helm chart includes a PVC template (`azure-k3s-cluster/myapp/templates/pvc.yaml`) enabled in prod. It demonstrates defining PVCs at the Helm chart level — AKS automatically provisions the backing PV via the Azure Disk CSI driver when the claim is created (no manual PV creation needed).

For a live example of dynamic volume provisioning in action, look at Elasticsearch: its StatefulSet uses `volumeClaimTemplates`, which creates and binds PVCs automatically when the pod starts. You can inspect these with:

```bash
kubectl get pvc -n elastic
```

---

## Application endpoints

| Endpoint | Method | Body | Description |
|---|---|---|---|
| `/api/ping` | GET | — | health check |
| `/api/health` | GET | — | readiness check |
| `/api/prom_metrics` | GET | — | Prometheus metrics |
| `/api/session` | GET | — | get current session |
| `/api/login` | POST | `{ email, password }` | login |
| `/api/register` | POST | `{ email, password, name }` | register |

---

## Stopping and starting the cluster

**Stop everything** (run before closing your laptop — the cluster burns money when idle):
```bash
az postgres flexible-server stop --resource-group rg-aware-moray --name cluster-maximum-snail-pg-dev
az postgres flexible-server stop --resource-group rg-aware-moray --name cluster-maximum-snail-pg-prod
az aks stop --resource-group rg-aware-moray --name cluster-maximum-snail
```

**Start everything:**
```bash
az postgres flexible-server start --resource-group rg-aware-moray --name cluster-maximum-snail-pg-dev
az postgres flexible-server start --resource-group rg-aware-moray --name cluster-maximum-snail-pg-prod
az aks start --resource-group rg-aware-moray --name cluster-maximum-snail

# Refresh kubeconfig after start:
az aks get-credentials --resource-group rg-aware-moray --name cluster-maximum-snail --overwrite-existing
```

After starting, wait for nodes to be `Ready`, reconnect ArgoCD CLI (port-forward again), and verify all pods are healthy before using the cluster.

**Teardown:**
```bash
cd azure-k3s-cluster
terraform destroy -var="discord_webhook_url=x"
```

---

## Cost

Running cost is roughly €14–16/day when the cluster is active. Stop everything when not in use. The main cost drivers are the AKS VM and the PostgreSQL servers — particularly the prod PostgreSQL if HA mode is enabled.
