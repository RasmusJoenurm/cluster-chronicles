# Kubernetes Project Requirements — Answers

## Mandatory

---

### 1. Student demonstrates understanding of key Kubernetes architecture components. Student should be able to describe the roles of the API server, etcd, controller manager, scheduler, kubelet.

**API server** is the front door to the cluster. Every kubectl command, every ArgoCD sync, every internal component that wants to read or change cluster state goes through it. It validates and processes REST requests and persists the resulting state to etcd. Nothing talks directly to etcd except the API server.

**etcd** is the cluster's key-value store — the single source of truth for all cluster state. If etcd goes down the cluster can't be modified, though running workloads continue. In this project Terraform provisions an AKS cluster where Microsoft manages the etcd instance in the control plane.

**Controller manager** runs a set of controllers (Deployment controller, ReplicaSet controller, etc.) in a single process. Each controller watches the current state in etcd via the API server and reconciles it toward the desired state. For example, if a backend pod crashes, the ReplicaSet controller notices the replica count is below desired and creates a new pod.

**Scheduler** watches for pods that have no node assigned and picks the best node for them based on resource requests, affinity rules, taints, and tolerations. In this project the backend deployment requests `cpu: 10m, memory: 192Mi` — the scheduler uses these to find a node that can fit the pod.

**Kubelet** runs on every worker node and is responsible for actually running the containers. It watches the API server for pods assigned to its node, tells the container runtime (containerd on AKS) to pull images and start containers, runs liveness/readiness probes, and reports pod status back to the API server.

---

### 2. Student can articulate the benefits and drawbacks of using Kubernetes over traditional VM-based deployments.

**Benefits:**
- **Declarative configuration** — you describe what you want, Kubernetes figures out how to get there and keeps it that way. A VM approach requires imperative scripts and manual intervention when something drifts.
- **Self-healing** — if a pod crashes, Kubernetes restarts it. If a node goes down, pods are rescheduled. No on-call engineer needed for routine failures.
- **Efficient resource usage** — multiple workloads share the same node pool, with resource requests/limits preventing any one workload from starving the rest. On a VM you typically dedicate the whole VM to one service.
- **Horizontal scaling** — HPA scales replicas in seconds based on CPU/memory metrics. Scaling a VM fleet requires provisioning new machines.
- **Consistent environments** — containers bundle their dependencies. No "works on my machine" because the container running in prod is exactly the image built in CI.

**Drawbacks:**
- **Significant operational complexity** — there are many moving parts (etcd, API server, controllers, CNI, CSI, etc.). The learning curve is steep.
- **Overhead for simple apps** — a single-service app with low traffic is often better served by a simple VM or a PaaS. Kubernetes adds complexity without proportional benefit at small scale.
- **Networking is non-trivial** — debugging pod-to-pod connectivity, DNS resolution, and service mesh configuration takes expertise.
- **Stateful workloads are harder** — Kubernetes was designed for stateless workloads. Running databases (like Elasticsearch in this project) requires careful handling of persistent volumes and StatefulSets.

---

### 3. Student can explain the purpose and benefits of using namespaces in Kubernetes.

Namespaces are a way to logically divide a single physical cluster into multiple virtual clusters. They provide:

- **Isolation** — workloads in different namespaces don't interfere with each other by name. Two apps can both have a service called `backend` as long as they're in different namespaces.
- **Access control scope** — RBAC policies can be applied per namespace. ArgoCD's image-updater service account is granted rights only within the `gitops-galaxy` project's namespaces, not cluster-wide.
- **Resource quotas** — each namespace can have a `ResourceQuota` capping total CPU, memory, and pod counts. In this project the app Helm chart deploys a ResourceQuota per environment (`azure-k3s-cluster/myapp/templates/resourcequota.yaml`).
- **Network policies** — policies are namespace-scoped, making it easier to restrict which namespaces can talk to which.
- **Operational clarity** — separating concerns by namespace (`monitoring`, `elastic`, `app-dev`, `app-prod`, `argocd`, `external-secrets`, `ingress-nginx`) makes `kubectl get pods -n monitoring` return only the relevant pods rather than everything on the cluster.

---

### 4. Student can explain the difference between a Deployment and a StatefulSet in Kubernetes and when to use one over the other.

**Deployment** is designed for stateless workloads. Pods are interchangeable — if one is replaced the new pod gets a random name and can land on any node. Scaling up creates identical replicas; scaling down deletes arbitrary pods. This project's frontend and backend both use Deployments (`azure-k3s-cluster/myapp/templates/deployment.yaml`) because they hold no local state — all persistent data lives in PostgreSQL.

**StatefulSet** is designed for stateful workloads that need stable identity. Each pod gets a predictable name (`elasticsearch-master-0`, `elasticsearch-master-1`, etc.), a stable DNS name, and its own PersistentVolumeClaim. Pods are created and deleted in order. This project uses a StatefulSet for Elasticsearch (`azure-k3s-cluster/manifests/argocd/apps/elasticsearch.yaml`) because ES nodes need stable hostnames to form a cluster and each node's data must stay associated with that specific node even after a restart.

**Rule of thumb:** if your app doesn't need to know which replica it is, use a Deployment. If your app needs a stable hostname, ordered startup/shutdown, or per-replica persistent storage, use a StatefulSet.

---

### 5. Student can describe the Kubernetes networking model and how pods communicate with each other across nodes.

Kubernetes uses a flat network model with three rules:
1. Every pod gets its own IP address.
2. Pods on any node can reach pods on any other node using those IPs directly — no NAT.
3. The IP a pod sees for itself is the same IP other pods use to reach it.

This is implemented by a CNI (Container Network Interface) plugin. AKS uses Azure CNI or kubenet depending on configuration — this cluster uses `kubenet` (`azure-k3s-cluster/main.tf` line 43).

When pod A in `app-dev` talks to the backend service, it resolves `myapp-backend.app-dev.svc.cluster.local` via CoreDNS, which returns the ClusterIP of the Service. kube-proxy (or iptables rules) on the node then NATTs the request to one of the backend pod IPs. The response comes back directly. Across nodes, the CNI plugin handles routing at the network layer.

---

### 6. Student can explain the purpose of the kube-proxy component in Kubernetes and how it facilitates service load balancing.

kube-proxy runs on every node and maintains network rules (iptables or IPVS) that implement Kubernetes Services. When a Service is created, the API server notifies kube-proxy, which programs rules so that traffic to the Service's ClusterIP:Port gets forwarded to one of the healthy pod IPs behind it.

For example, when the frontend contacts `myapp-backend:8080`, the request hits the ClusterIP. kube-proxy's iptables rules intercept it and DNAT it to one of the backend pod IPs using round-robin selection. The pod responds directly to the caller — the return path doesn't go through kube-proxy.

In IPVS mode (not used here) the load balancing is more sophisticated and scales better for large clusters with many services and endpoints.

---

### 7. Student can explain the concept of Kubernetes Operators and how they extend Kubernetes functionality.

An Operator is a Kubernetes controller that manages a custom resource type (defined via a CRD — CustomResourceDefinition). It encodes operational knowledge that would otherwise require a human: how to install, upgrade, back up, or scale a specific application.

This project uses two Operators:

**External Secrets Operator** — installed via the `external-secrets` ArgoCD app (`azure-k3s-cluster/manifests/argocd/apps/external-secrets.yaml`). It introduces a `ClusterSecretStore` CRD (pointing to HCP Vault) and `ExternalSecret` CRDs per environment. The operator watches ExternalSecret objects, fetches values from Vault, and reconciles the corresponding Kubernetes Secrets. A human would otherwise have to manually create and rotate secrets.

**ArgoCD** — itself an Operator. It introduces `Application` and `AppProject` CRDs. The ArgoCD controller watches Application objects and reconciles the cluster state to match what's in the git repo. All the YAML files under `azure-k3s-cluster/manifests/argocd/apps/` are instances of the `Application` CRD.

---

### 8. Student can explain the limitations of Minikube compared to a production Kubernetes cluster and identify features that are not available or behave differently.

Minikube runs a single-node cluster locally, which creates several gaps:

- **No real LoadBalancer** — Minikube doesn't provision cloud load balancers. Services of type `LoadBalancer` stay in `<pending>` unless you use `minikube tunnel`. This project needs a real LoadBalancer for `ingress-nginx` (`azure-k3s-cluster/manifests/argocd/apps/ingress-nginx.yaml`) — on AKS, Azure provisions a real LB automatically.
- **Single node** — there's no node failure testing, no pod anti-affinity across nodes, no topology-aware scheduling. All pods land on the same machine.
- **No cloud storage classes** — dynamic PV provisioning backed by Azure Disk (`azure-k3s-cluster/myapp/templates/pvc.yaml`) doesn't work on Minikube without a local storage provisioner.
- **Limited resources** — Minikube runs in a VM with whatever RAM you allocate. This cluster runs Elasticsearch, Prometheus, Grafana, Loki, Kibana and three app environments simultaneously — that wouldn't fit comfortably in a standard Minikube instance.
- **No HA control plane** — Minikube's API server is a single process. Production AKS runs multiple control plane replicas managed by Microsoft.
- **Networking differences** — real CNI plugins like Azure CNI behave differently from Minikube's built-in networking, especially around DNS and pod CIDR ranges.

---

### 9. Student can explain the use of Kubernetes probes (readiness, liveness, startup) in deployment manifests.

**Liveness probe** tells Kubernetes whether the container is still alive. If it fails, Kubernetes kills the container and restarts it. Used to recover from deadlocks or corrupted state. In this project the backend liveness probe hits `/api/health` on port 8080 (`deployment.yaml` lines 173–176). If the app gets stuck and stops responding, Kubernetes restarts it automatically.

**Readiness probe** tells Kubernetes whether the container is ready to receive traffic. If it fails, the pod is removed from the Service's endpoint list — no traffic is routed to it — but the container is not restarted. Used during startup and for graceful degradation. Both frontend and backend have readiness probes (`deployment.yaml` lines 67–70 for frontend, 177–180 for backend). This ensures traffic only reaches pods that are fully initialized.

**Startup probe** (not used in this project) is useful for slow-starting containers. It gives the container extra time to start before liveness/readiness probes kick in, preventing premature restarts.

The `initialDelaySeconds: 10` on both probes (`azure-k3s-cluster/myapp/values.yaml`) gives the app time to connect to PostgreSQL before the first probe fires.

---

### 10. Student can explain how to implement resource requests and limits for pods and describe what happens if a pod exceeds its memory limit.

**Requests** are what the scheduler uses to decide which node to place a pod on. Kubernetes guarantees that the node has at least that much capacity available for the pod.

**Limits** are the hard cap. The container runtime enforces them at runtime.

In this project, the backend is configured in `azure-k3s-cluster/myapp/values.yaml`:
```yaml
resources:
  requests:
    cpu: 10m
    memory: 192Mi
  limits:
    cpu: 400m
    memory: 384Mi
```

These are applied in `deployment.yaml` lines 181–182.

**If a pod exceeds its memory limit**, the Linux kernel's OOM killer terminates the process. Kubernetes sees the container as `OOMKilled`, increments the restart counter, and restarts the container (subject to the restart policy). If this happens repeatedly, the pod enters `CrashLoopBackOff`. The `ContainerMemoryLimitHigh` alert (`kube-prometheus-stack.yaml` line 80) fires at 80% of limit, giving warning before a full OOM kill.

CPU limits work differently — a pod that exceeds its CPU limit is throttled (slowed down), not killed.

---

### 11. Student can explain the purpose of init containers in a pod and provide an example where init containers solve a deployment problem.

Init containers run to completion before the main containers start. They share the pod's volumes and network namespace but have a separate image and lifecycle. Each init container must succeed before the next one starts.

**Common uses:** waiting for a dependency to be ready, fetching configuration files, running database migrations, or setting file permissions on a shared volume.

**Real example in this project:** the Kibana dashboard import job (`azure-k3s-cluster/manifests/monitoring-addons/kibana-dashboard-import-job.yaml`) uses an init container called `wait-for-kibana`. It polls Kibana's `/api/status` endpoint every 10 seconds until Kibana reports `"level":"available"`. Only then does the main container run and import the three dashboards. Without this init container, the import would fail immediately if it started before Kibana was ready, and the dashboards would never get created.

---

### 12. Kubernetes manifests are created for backend and frontend deployments.

Implemented via a Helm chart at `azure-k3s-cluster/myapp/`. Key templates:

- **Deployments:** `azure-k3s-cluster/myapp/templates/deployment.yaml` — a single file that renders both the frontend Deployment (line 1) and the backend Deployment (line 86).
- **Services:** `azure-k3s-cluster/myapp/templates/service.yaml` — ClusterIP services for both.
- **Ingress:** `azure-k3s-cluster/myapp/templates/ingress.yaml` — routes `/api` to backend, `/` to frontend when enabled.
- **HPA:** `azure-k3s-cluster/myapp/templates/hpa.yaml` — HorizontalPodAutoscaler for both components.
- **PVC:** `azure-k3s-cluster/myapp/templates/pvc.yaml` — persistent storage for backend.
- **Secrets:** `azure-k3s-cluster/myapp/templates/externalsecret.yaml` — ExternalSecret pulling credentials from Vault.

---

### 13. Application manifests are successfully applied and deployed.

ArgoCD manages three environments, each as a separate Application CRD pointing to this repo:

- `azure-k3s-cluster/manifests/argocd/apps/myapp-dev.yaml` — deploys to `app-dev` namespace using `values.yaml` + `values-dev.yaml`
- `azure-k3s-cluster/manifests/argocd/apps/myapp-staging.yaml` — deploys to `app-staging`
- `azure-k3s-cluster/manifests/argocd/apps/myapp-prod.yaml` — deploys to `app-prod`

All three have `automated: prune: true, selfHeal: true` — ArgoCD continuously reconciles. The root application (`azure-k3s-cluster/manifests/argocd/root-application.yaml`) watches the `apps/` directory and deploys all Application manifests found there, making the entire setup self-bootstrapping.

---

### 14. Upon startup, backend has 1 replica and frontend 2 replicas.

Set in `azure-k3s-cluster/myapp/values.yaml`:
- `frontend.replicaCount: 2` (line 28)
- `backend.replicaCount: 1` (line 62)

These are the chart defaults applied when no environment override exists. The Deployment template at `deployment.yaml` line 10 and line 95 renders these values. Per-environment values files override for operational reasons (dev runs 1/1 to save resources on the single-node cluster; prod runs 3/3 for resilience).

---

### 15. Services and Ingress are configured. Ensure that the services enable internal communication and the ingress allows external access.

**Services** (`azure-k3s-cluster/myapp/templates/service.yaml`): both frontend and backend have `type: ClusterIP`. ClusterIP services assign a stable internal IP and DNS name (`myapp-frontend.app-prod.svc.cluster.local`, `myapp-backend.app-prod.svc.cluster.local`) so pods can communicate internally without hardcoded IPs.

**Ingress controller**: `azure-k3s-cluster/manifests/argocd/apps/ingress-nginx.yaml` deploys the `ingress-nginx` Helm chart with `service.type: LoadBalancer`. AKS provisions an Azure Load Balancer that gets a public IP, making the cluster reachable from outside.

**Ingress resource**: enabled in `azure-k3s-cluster/myapp/values-prod.yaml` with `ingress.enabled: true` and `className: nginx`. The template (`azure-k3s-cluster/myapp/templates/ingress.yaml`) routes `/api/*` to the backend service and `/` to the frontend service. Once the LB IP is known, the host can be set to `myapp.<IP>.nip.io` for a proper external URL.

---

### 16. Student can troubleshoot deployment issues. Use of kubectl commands to diagnose and fix issues.

Standard troubleshooting workflow:

```bash
# See the overall state of pods — look for CrashLoopBackOff, Error, Pending, OOMKilled
kubectl get pods -n app-dev

# Get the full picture for a specific pod — events section is the most useful part
kubectl describe pod <pod-name> -n app-dev

# Read container logs (add --previous for the last crashed instance)
kubectl logs <pod-name> -n app-dev
kubectl logs <pod-name> -n app-dev --previous

# Exec into a running container for live investigation
kubectl exec -it <pod-name> -n app-dev -- /bin/sh

# Check if the service selector actually matches the pods
kubectl get endpoints <service-name> -n app-dev

# Check HPA decisions
kubectl describe hpa -n app-prod

# Check ArgoCD sync status
argocd app get myapp-dev
argocd app sync myapp-dev
```

During this project: Kibana was stuck because the pre-install job left a Terminating pod. Fixed with `kubectl delete pods -n elastic --field-selector=status.phase=Failed`. The ES exporter was getting HTTP 401 — diagnosed by checking pod logs (`kubectl logs -n elastic <exporter-pod>`), then fixed by replacing `existingSecret` with `extraEnv` + `extraArgs` in the Helm values.

---

### 17. Student can explain how to configure network policies to restrict pod-to-pod communication and address security considerations.

By default, Kubernetes allows all pod-to-pod communication. `NetworkPolicy` resources restrict this.

A typical hardened setup would have:
- A default-deny policy in each namespace blocking all ingress and egress
- Explicit allow rules for required paths (frontend → backend, backend → postgres, monitoring → all app namespaces for scraping)

Example: restrict the backend to only accept traffic from the frontend:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-allow-frontend-only
  namespace: app-prod
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/component: backend
  ingress:
    - from:
      - podSelector:
          matchLabels:
            app.kubernetes.io/component: frontend
```

In this project, NetworkPolicies were not implemented — the focus was on GitOps, observability, and secret management. Namespace isolation (separate namespaces for `monitoring`, `elastic`, `app-dev/prod`) provides a layer of logical separation. A production hardening step would add explicit NetworkPolicies.

---

### 18. Student can explain the difference between ClusterIP, NodePort, and LoadBalancer service types and justify the choice of specific service types for components.

**ClusterIP** (default) — assigns a virtual IP only reachable inside the cluster. Used for all internal service-to-service communication. All app services in this project (frontend, backend) are ClusterIP — they don't need to be directly reachable from outside, only through the Ingress.

**NodePort** — exposes the service on a static port on every node's external IP (range 30000–32767). Any traffic hitting `<node-ip>:<node-port>` reaches the service. Useful for development or bare-metal clusters without a load balancer, but not ideal for production (exposes a port on every node, IP is the node's IP which can change).

**LoadBalancer** — provisions an external cloud load balancer. Used in this project for `ingress-nginx` (`ingress-nginx.yaml`) because it's the single entry point for all external traffic. AKS automatically provisions an Azure Load Balancer with a public IP. This is the right choice for production external traffic — the LB handles TLS termination, health checks, and distributes traffic across ingress controller replicas.

**Why not LoadBalancer for each app service?** It would create a separate cloud LB per service, which is expensive and hard to manage. The Ingress pattern uses one LB and routes based on path rules — much more cost effective.

---

### 19. Student can explain the importance of persistent storage in Kubernetes.

Pods are ephemeral — when a pod is killed and replaced, its local filesystem is wiped. For stateless apps (like this project's frontend and backend) that's fine because all state lives in an external database. But for stateful workloads, data must survive pod restarts.

Persistent storage in Kubernetes is provided via PersistentVolumes (PVs) and PersistentVolumeClaims (PVCs). The PV is the actual storage resource (an Azure Disk, NFS share, etc.). The PVC is the pod's request for storage. Kubernetes binds the PVC to a suitable PV.

In this project, Elasticsearch uses persistent storage to survive restarts — without it, all indexed logs would be lost every time the ES pod is replaced. The `volumeClaimTemplates` in the ES StatefulSet automatically creates a PVC per replica, and AKS's Azure Disk CSI driver dynamically provisions the underlying PV.

---

### 20. Persistent Volumes (PVs) and Persistent Volume Claims (PVCs) are defined.

**Application PVC**: `azure-k3s-cluster/myapp/templates/pvc.yaml` — a PVC template in the app Helm chart, enabled in prod via `values-prod.yaml` (`backend.persistence.enabled: true`). Uses `accessModes: ReadWriteOnce` and leaves `storageClassName` empty, which means AKS uses the default StorageClass (Azure Disk CSI). When the PVC is created, AKS dynamically provisions a PV (Azure Disk) and binds it automatically — no manual PV creation required.

**Elasticsearch PVCs**: the Elasticsearch Helm chart (`azure-k3s-cluster/manifests/argocd/apps/elasticsearch.yaml`) uses `volumeClaimTemplates` in its StatefulSet. Each ES replica gets its own `10Gi` PVC (`ReadWriteOnce`). These PVCs and their backing PVs can be inspected after deployment:
```bash
kubectl get pvc -n elastic
kubectl get pv
```

---

### 21. Student can explain the difference between ReadWriteOnce, ReadOnlyMany, and ReadWriteMany access modes for PersistentVolumes and justify the choice of access modes used.

**ReadWriteOnce (RWO)** — the volume can be mounted read-write by a single node at a time. Multiple pods on the same node can use it, but pods on different nodes cannot. This is the mode used for both the app PVC (`pvc.yaml` line 11) and Elasticsearch. It maps naturally to Azure Disk volumes, which are block devices that can only attach to one VM at a time.

**ReadOnlyMany (ROX)** — the volume can be mounted read-only by many nodes simultaneously. Useful for shared configuration or static content that multiple pods need to read but not write.

**ReadWriteMany (RWX)** — the volume can be mounted read-write by many nodes simultaneously. Requires a networked filesystem like NFS or Azure Files. More expensive and with higher latency than block storage.

**Justification for RWO**: Elasticsearch nodes own their data exclusively — no other pod should write to the same data directory simultaneously. Azure Disk provides the best performance for this use case. The backend PVC is also RWO since only one backend pod needs to write to it at a time.

---

### 22. Student can explain how to handle potential data loss scenarios when pods with persistent storage are rescheduled to different nodes.

When a pod with a PVC is rescheduled to a different node:
1. The PVC remains — it is not deleted when the pod is.
2. Kubernetes rebinds the pod to the same PVC.
3. The PV (Azure Disk) must be detached from the old node and reattached to the new node. The Azure Disk CSI driver handles this automatically, but it takes 30–60 seconds. During that window the pod is in `ContainerCreating`.

**Potential data loss scenarios and mitigations:**
- **Pod killed mid-write** — the filesystem journal on the Azure Disk handles this. EXT4/XFS journals ensure the disk is left in a consistent state on restart.
- **Node goes down uncleanly** — the disk may still be "attached" to the dead node in Azure's control plane. The CSI driver has a force-detach mechanism that waits for a timeout then forcibly detaches. The pod won't start until this completes.
- **Zone-locked volumes** — Azure Disk is tied to the availability zone of the node it was first created in. If AKS reschedules the pod to a node in a different zone, the attach will fail. For cross-zone resilience, Azure Files (RWX) or geo-redundant storage is needed.
- **Elasticsearch specifically** — ES has built-in replication at the application level (shard replicas). In a multi-node cluster, even if one node's disk is corrupted, data is recoverable from replicas. This cluster runs a single ES node, so disk failure means data loss — acceptable for a demo environment.

---

### 23. CI/CD tool is deployed on the Kubernetes cluster.

ArgoCD is deployed to the `argocd` namespace via Terraform's Helm provider in `azure-k3s-cluster/argocd.tf`. The `helm_release` resource installs the `argo-cd` chart from `https://argoproj.github.io/argo-helm` with configuration for the image-updater service account. This means ArgoCD is provisioned as part of `terraform apply` — no manual installation step required.

---

### 24. Student can articulate their choice of chosen CI/CD tool.

This project uses a two-layer CI/CD setup:

**GitHub Actions** (`.github/workflows/gitops-cicd.yaml`) handles the build side: compiling Docker images, pushing to Docker Hub, updating image tags in Helm values files, and triggering ArgoCD syncs. It was chosen because the source code lives on GitHub (native integration, no additional setup) and it's the industry standard for build pipelines with extensive action marketplace support.

**ArgoCD** handles the deployment side. It was chosen because:
- **Pull-based GitOps** — ArgoCD pulls from git rather than being pushed to by a CI runner. This means the cluster never needs to expose a deployment API to the internet.
- **Declarative state** — the cluster state is always a reflection of the git repo. Drift is detected and corrected automatically.
- **Multi-environment support** — three Application manifests (dev, staging, prod) each tracking the same Helm chart with different values files. One code change propagates through all environments in a controlled way.
- **Built-in rollback** — `argocd app rollback` reverts to any previous synced state. Wired into the CI workflow at lines 85–87 (dev) and 133–135 (prod).
- **ArgoCD Image Updater** — watches Docker Hub for new image tags and commits them back to git automatically, closing the GitOps loop without a CI trigger.

---

### 25. CI/CD tool is configured to interact with the Kubernetes cluster.

ArgoCD runs inside the cluster and uses its in-cluster service account to apply manifests — no external kubeconfig needed.

GitHub Actions connects to ArgoCD via the ArgoCD CLI using the `ARGOCD_SERVER` and `ARGOCD_AUTH_TOKEN` repository secrets. The workflow (`gitops-cicd.yaml` lines 65–67) logs in to ArgoCD, then triggers app syncs. The `deploy-dev` job runs `argocd app sync` and `argocd app wait`, then rolls back on failure.

ArgoCD is configured with a root Application (`azure-k3s-cluster/manifests/argocd/root-application.yaml`) that watches the `azure-k3s-cluster/manifests/argocd/apps/` directory. Any new Application manifest committed to that directory is automatically picked up and deployed — the entire infrastructure is self-describing from git.

---

### 26. Student can demonstrate how to secure secrets used in the CI/CD pipeline and explain the management and rotation of these secrets.

**CI/CD pipeline secrets** (GitHub Actions): `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `ARGOCD_SERVER`, `ARGOCD_AUTH_TOKEN` are stored as GitHub repository secrets — encrypted at rest, injected as environment variables at runtime, never visible in logs.

**Application secrets** (database credentials, JWT key): managed via the Vault → ExternalSecrets pipeline:
1. Secrets live in HCP Vault at paths like `secret/data/myapp-prod/database`
2. The `ClusterSecretStore` (`azure-k3s-cluster/manifests/argocd/vault-clustersecretstore.yaml`) connects to Vault using a token stored in the `vault-token` K8s secret in `external-secrets` namespace
3. `ExternalSecret` CRDs per environment (`azure-k3s-cluster/myapp/templates/externalsecret.yaml`) instruct the operator to pull specific keys and create/update `app-db-credentials` K8s secrets
4. Pods consume the K8s secret as env vars via `secretKeyRef` (`deployment.yaml` lines 144–170)
5. No credentials appear in any git-committed file

**Rotation**: to rotate a credential, update the value in Vault. The ExternalSecret refreshes on its 1-hour interval, or can be force-triggered:
```bash
kubectl annotate externalsecret app-db-credentials -n app-prod \
  force-sync=$(date +%s) --overwrite
```
The new secret is applied to the pod on the next restart or via a rolling update.

**Other one-time secrets** (`elastic-credentials`, `grafana-admin-secret`, `alertmanager-discord-config`) are created manually with `kubectl create secret` and never committed to git.

---

### 27. Student can explain how to implement rolling updates in deployment strategy and handle failed deployments and rollbacks.

**Rolling update strategy** is configured in `deployment.yaml` lines 14–17 (frontend) and 99–102 (backend):
```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```
`maxUnavailable: 0` means the old pods are not terminated until a new pod is ready — zero downtime. `maxSurge: 1` means one extra pod is spun up during the transition. A new image tag is deployed by committing updated values files — ArgoCD detects the change and triggers the rollout.

**Rollback**: ArgoCD maintains a history of synced states. To roll back:
```bash
argocd app rollback myapp-prod
```
This reverts the cluster to the previous Helm release. The CI workflow does this automatically on failure (`gitops-cicd.yaml` line 135). Since image tags are committed to git, a git revert also achieves rollback and gets picked up by ArgoCD's auto-sync.

---

### 28. Prometheus is deployed and configured to scrape metrics.

The `kube-prometheus-stack` Helm chart is deployed via `azure-k3s-cluster/manifests/argocd/apps/kube-prometheus-stack.yaml`. It includes Prometheus, Grafana, Alertmanager, node-exporter (for node-level metrics), and kube-state-metrics (for Kubernetes object metrics). The default scrape interval is 15 seconds. Prometheus discovers scrape targets via ServiceMonitor CRDs (see requirement 30).

---

### 29. Student can demonstrate how to implement custom metrics in the application and ensure these are scraped by Prometheus.

The Go backend exposes a custom counter metric `active_user_registrations_total` defined in `backend/packages/metrics/metrics.go` line 35–40:
```go
ActiveUserRegistrationsTotal = promauto.NewCounter(
    prometheus.CounterOpts{
        Name: "active_user_registrations_total",
        Help: "Total number of successful user registrations.",
    },
)
```

It is incremented in `backend/packages/api/userController.go` on every successful registration. The metrics endpoint `/api/prom_metrics` is registered in the router and exposes all Prometheus metrics (including this custom one) in the standard Prometheus text format. The ServiceMonitor (`azure-k3s-cluster/manifests/monitoring-addons/backend-servicemonitor.yaml`) points Prometheus at `/api/prom_metrics` with a 15-second scrape interval.

In addition, the backend exposes `http_requests_total` (counter, by method/path/status) and `http_request_duration_seconds` (histogram) via middleware in `backend/packages/metrics/metrics.go` lines 14–31.

---

### 30. Student can show how to configure Prometheus to use service discovery for scraping metrics and address challenges in ensuring all necessary targets are discovered.

Prometheus uses **ServiceMonitor** CRDs (provided by the Prometheus Operator in kube-prometheus-stack) for service discovery. Instead of hardcoding scrape targets in prometheus.yaml, you deploy a ServiceMonitor and the operator automatically updates Prometheus's configuration.

`azure-k3s-cluster/manifests/monitoring-addons/backend-servicemonitor.yaml`:
- `namespaceSelector` watches `app-dev` and `app-prod`
- `selector.matchLabels: app.kubernetes.io/component: backend` matches backend pods
- `endpoints[].path: /api/prom_metrics` on port `http` at 15-second interval
- `labels: release: kube-prometheus-stack` — this is the critical part. The Prometheus Operator only picks up ServiceMonitors that have a label matching its `serviceMonitorSelector`. The kube-prometheus-stack chart defaults to `release: kube-prometheus-stack`.

**Challenge encountered**: if you use a selector like `app: backend` instead of `app.kubernetes.io/component: backend`, the ServiceMonitor matches nothing. The Helm chart's `_helpers.tpl` generates `app.kubernetes.io/component` labels — any ServiceMonitor using the wrong label key silently discovers zero targets.

---

### 31. Grafana Dashboards are configured.

Three dashboards are provisioned as ConfigMaps in `azure-k3s-cluster/manifests/monitoring-addons/`, all labelled `grafana_dashboard: "1"` so Grafana's sidecar picks them up automatically on startup:

- **Cluster Performance** (`grafana-dashboard-vm.yaml`) — node CPU, memory, disk, network via node-exporter metrics
- **Pod and Container** (`grafana-dashboard-docker.yaml`) — container CPU/memory usage, restart counts via cAdvisor metrics
- **Application Performance** (`grafana-dashboard-configmap.yaml`) — HTTP request rate by endpoint, error rate, p50/p95/p99 latency, and the custom `active_user_registrations_total` metric

---

### 32. EFK stack is deployed and Fluentd/Fluent Bit is configured to collect logs.

This project uses **Filebeat** (not Fluentd) as the log collector — it is the modern Elastic-native alternative. All four EFK components are deployed via ArgoCD:

- **Elasticsearch** (`apps/elasticsearch.yaml`) — stores logs in `logstash-*` indices
- **Filebeat** (`apps/filebeat.yaml`) — DaemonSet running on every node. Configured to collect container logs from `/var/log/containers/*.log` and system logs, enrich them with Kubernetes metadata via `add_kubernetes_metadata`, and ship to Logstash
- **Logstash** (`manifests/monitoring-addons/pipeline-deploy.yaml` + `pipeline.yaml`) — receives from Filebeat on port 5044, filters for alert patterns, forwards to Elasticsearch and fires Discord webhooks on matches
- **Kibana** (`apps/kibana.yaml`) — visualisation layer

Loki + Promtail (`apps/loki-stack.yaml`) are also deployed as a complementary log aggregation layer, integrated as a Grafana datasource.

---

### 33. Student can explain how to set up log rotation and retention policies in the EFK stack and manage log storage to prevent disk space issues.

**Index lifecycle management (ILM)**: Elasticsearch manages log retention through ILM policies. Indices created by Logstash follow the pattern `logstash-YYYY.MM.DD`. An ILM policy can define:
- **Hot phase**: new data written here, SSD-backed if available
- **Warm phase**: data moved here after N days, compressed
- **Cold phase**: low-traffic read-only access
- **Delete phase**: indices deleted after X days

To prevent disk exhaustion on this single-node cluster (10Gi disk per `volumeClaimTemplates` in `elasticsearch.yaml`), a retention policy deleting indices older than 7 days is recommended:
```bash
curl -X PUT "https://localhost:9200/_ilm/policy/logstash-policy" \
  -H "Content-Type: application/json" \
  -d '{"policy":{"phases":{"delete":{"min_age":"7d","actions":{"delete":{}}}}}}'
```

**Filebeat log rotation**: Filebeat tracks file offsets in a registry, so it handles log rotation transparently — when the container runtime rotates `/var/log/containers/*.log`, Filebeat detects the new inode and continues from the new file.

**Monitoring disk usage**: the `NodeDiskLow` alert (`kube-prometheus-stack.yaml` line 53) fires when available disk falls below 20%, providing early warning before Elasticsearch runs out of space and goes read-only.

---

### 34. Kibana Dashboards are demonstrated.

Three dashboards are imported via an ArgoCD PostSync job (`azure-k3s-cluster/manifests/monitoring-addons/kibana-dashboard-import-job.yaml`). The job:
1. Runs an init container that waits for Kibana to report `"level":"available"` before proceeding
2. Uses `curl` to POST each dashboard NDJSON file to Kibana's `/api/saved_objects/_import` endpoint
3. Dashboard definitions are stored in `azure-k3s-cluster/manifests/monitoring-addons/kibana-dashboards-configmap.yaml`

The three dashboards:
- **Cluster Logs** — system-level logs from all nodes
- **Application Logs** — logs from the frontend and backend containers
- **Pod and Container Logs** — per-pod/container log streams

Access: `kubectl port-forward svc/kibana-kibana 5601:5601 -n elastic` → `http://localhost:5601` (HTTP, not HTTPS).

---

### 35. Student can describe the process of defining alert rules and routing them through Alertmanager.

**Defining rules**: alert rules are defined in `azure-k3s-cluster/manifests/argocd/apps/kube-prometheus-stack.yaml` under `additionalPrometheusRulesMap`. The Prometheus Operator reads these and creates `PrometheusRule` CRDs in the cluster. Each rule has a PromQL expression (`expr`), a firing duration (`for`), a severity label, and human-readable annotations.

**Routing through Alertmanager**: when a rule's expression becomes true for the `for` duration, Prometheus sends a firing alert to Alertmanager. The Alertmanager config (stored in the `alertmanager-discord-config` K8s secret, created by `scripts/create-alertmanager-secret.sh`) defines:
- A default route catching all alerts → `discord-warning` receiver
- A sub-route for `severity="critical"` → `discord-critical` receiver
- Both receivers use Discord webhooks with formatted messages

The config is referenced in the kube-prometheus-stack values: `alertmanagerSpec.configSecret: alertmanager-discord-config`.

---

### 36. Student can show how to configure alerting for frequent pod restarts and implement alert grouping and throttling to reduce alert fatigue.

**Pod restart alert** (`kube-prometheus-stack.yaml` line 71):
```yaml
- alert: ContainerRestartingFrequently
  expr: increase(kube_pod_container_status_restarts_total[15m]) > 3
  for: 1m
```
Fires when any container restarts more than 3 times in a 15-minute window.

**Throttling and grouping** is configured in the Alertmanager config (`scripts/create-alertmanager-secret.sh` lines 11–14):
```yaml
group_by: ['alertname', 'namespace', 'pod', 'job']
group_wait: 30s
group_interval: 5m
repeat_interval: 2h
```
- `group_by` — alerts with the same alertname+namespace+pod are batched into one notification instead of firing individually
- `group_wait: 30s` — waits 30 seconds after the first alert in a group before sending, to collect related alerts
- `group_interval: 5m` — if new alerts join the group, wait 5 minutes before sending an update
- `repeat_interval: 2h` — a firing alert that hasn't resolved re-notifies after 2 hours, not on every evaluation

The inhibit rule in the config suppresses warning-severity alerts when a critical alert for the same pod is already firing, preventing double-notifications for the same root cause.

---

### 37. Alert is created for node CPU usage exceeding 80% for more than 5 minutes.

`NodeCPUHighUsage` — `kube-prometheus-stack.yaml` line 44:
```yaml
expr: (1 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))) * 100 > 80
for: 5m
severity: critical
```
Uses node-exporter's `node_cpu_seconds_total` metric. Calculates CPU usage as `1 - idle%`.

---

### 38. Alert is created for node available disk space falling below 20%.

`NodeDiskLow` — `kube-prometheus-stack.yaml` line 53:
```yaml
expr: (node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}) * 100 < 20
for: 5m
severity: critical
```
Excludes tmpfs and overlay filesystems (container layers) to avoid noise — only real persistent filesystems trigger it.

---

### 39. Alert is created for node memory usage exceeding 90% for more than 5 minutes.

`NodeMemoryHighUsage` — `kube-prometheus-stack.yaml` line 62:
```yaml
expr: (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100 > 90
for: 5m
severity: critical
```
Uses `MemAvailable` (not `MemFree`) which accounts for reclaimable cache, giving a more accurate picture of actual available memory.

---

### 40. Alert is created for a pod restarting more than 3 times in 15 minutes.

`ContainerRestartingFrequently` — `kube-prometheus-stack.yaml` line 71:
```yaml
expr: increase(kube_pod_container_status_restarts_total[15m]) > 3
for: 1m
severity: warning
```

---

### 41. Alert is created for container memory usage exceeding 80% of its limit.

`ContainerMemoryLimitHigh` — `kube-prometheus-stack.yaml` line 80:
```yaml
expr: (container_memory_working_set_bytes{container!="", pod!=""} / kube_pod_container_resource_limits{resource="memory", unit="byte"}) * 100 > 80
for: 5m
severity: warning
```
Uses `working_set_bytes` (not RSS) which is what Kubernetes uses for OOM decisions.

---

### 42. Alert is created for a pod being in a pending state for more than 5 minutes.

`PodStuckPending` — `kube-prometheus-stack.yaml` line 106:
```yaml
expr: kube_pod_status_phase{phase="Pending"} == 1
for: 5m
severity: warning
```
Common causes: insufficient node resources (scheduler can't find a node), PVC not binding, or image pull errors.

---

### 43. Alert is created for the Kubernetes API server becoming unreachable.

`InstanceDown` — `kube-prometheus-stack.yaml` line 89:
```yaml
expr: up == 0
for: 1m
severity: critical
```
The `up` metric is set to `0` by Prometheus when any scrape target (including the API server) becomes unreachable. Fires for any target down for more than 1 minute.

---

### 44. Alert is created for Elasticsearch cluster status changing to yellow or red.

`ElasticsearchClusterNotHealthy` — `kube-prometheus-stack.yaml` line 97:
```yaml
expr: elasticsearch_cluster_health_status{color=~"yellow|red"} == 1
for: 5m
severity: critical
```
This metric is provided by the `elasticsearch-exporter` (`apps/elasticsearch-exporter.yaml`). The exporter authenticates to Elasticsearch using credentials injected via `extraEnv` (from the `elastic-credentials` K8s secret) and passed as CLI args via `extraArgs`.

---

### 45. Alert is created for Fluentd log collection errors.

This project uses **Filebeat** rather than Fluentd. Two alerts cover log collection failures:

`FilebeatDown` — `kube-prometheus-stack.yaml` line 115: fires when the Filebeat DaemonSet has zero ready pods (complete log collection outage).

`FilebeatDegraded` — `kube-prometheus-stack.yaml` line 124: fires when the ratio of ready pods to desired pods drops below 1 (partial failure — some nodes losing log collection):
```yaml
expr: (kube_daemonset_status_number_ready{daemonset=~".*filebeat.*"} / kube_daemonset_status_desired_number_scheduled{daemonset=~".*filebeat.*"}) < 1
for: 5m
```

---

### 46. Student can explain the importance of RBAC in Kubernetes setup and provide examples.

RBAC (Role-Based Access Control) controls what Kubernetes API operations each identity (user, service account) can perform. Without RBAC, any compromised pod with a service account token could read secrets, delete deployments, or exfiltrate data from the entire cluster.

**In this project:**

- **ArgoCD Image Updater service account** — has a role granting only `get` and `update` on Applications in the `gitops-galaxy` project. It cannot modify other namespaces or read secrets. Defined in `azure-k3s-cluster/manifests/argocd/bootstrap/argocd-rbac-cm-image-updater-policy.yaml`.

- **App service account** — each environment's Helm release creates a dedicated service account (`azure-k3s-cluster/myapp/templates/serviceaccount.yaml`) for the frontend and backend pods. With RBAC, these accounts can be locked down to have zero Kubernetes API permissions — the pods only need to read secrets injected by the kubelet, not call the API server at all.

- **Principle of least privilege** — the ArgoCD Application CRD grants ArgoCD's service account only the permissions needed to apply manifests in the namespaces declared in the AppProject. It cannot create resources in arbitrary namespaces.

---

### 47. Student can explain the network segmentation within the cluster and provide examples.

Network segmentation in this cluster is primarily achieved through **namespaces** and **service selectors**:

- `monitoring` namespace — Prometheus, Grafana, Alertmanager. Only accessible via port-forward or Ingress. The ServiceMonitors reach into `app-dev` and `app-prod` to scrape metrics.
- `elastic` namespace — Elasticsearch, Kibana, Logstash, Filebeat. Logstash is only reachable on port 5044 by Filebeat pods. Elasticsearch's HTTPS port 9200 is accessed by Logstash, Kibana (via service account token), and the ES exporter.
- `app-dev`, `app-staging`, `app-prod` — completely separate namespaces for each environment. A pod in `app-dev` cannot accidentally reach `app-prod` services by name (different DNS namespace). Both communicate with the database in Azure (external to the cluster).
- `external-secrets` — the operator that fetches from Vault. Isolated so its Vault token secret is not accessible by app pods.
- `ingress-nginx` — the only namespace with a public-facing LoadBalancer. All external traffic enters here and is routed to the appropriate app namespace by Ingress rules.

---

### 48. Student can explain the use of Kubernetes Secrets for storing sensitive data.

Kubernetes Secrets store small amounts of sensitive data (passwords, tokens, keys) in the cluster's etcd. They are base64-encoded (not encrypted by default, though etcd encryption at rest can be enabled). Pods access them either as environment variables or mounted files.

In this project:
- `app-db-credentials` — created by ExternalSecrets, contains DB host/port/name/username/password/jwt_key. Consumed by the backend as env vars.
- `elastic-credentials` — manually created at cluster startup. Contains the Elasticsearch username and password. Used by Logstash, Kibana dashboard import job, and the ES exporter.
- `grafana-admin-secret` — manually created. Contains Grafana admin username and password. Referenced by the kube-prometheus-stack Helm values.
- `alertmanager-discord-config` — manually created by `scripts/create-alertmanager-secret.sh`. Contains the full Alertmanager YAML config including the Discord webhook URL.
- `vault-token` — manually created. Contains the HCP Vault token used by the ExternalSecrets operator.

None of these are committed to git. The principle: secrets that need to exist at runtime are created once manually and persist through cluster stop/start cycles.

---

### 49. Student can show how to mount Secrets as volumes or environment variables in pods.

The backend deployment (`azure-k3s-cluster/myapp/templates/deployment.yaml` lines 140–170) mounts all credentials as environment variables using `secretKeyRef`:

```yaml
- name: POSTGRES_SERVER_HOST
  valueFrom:
    secretKeyRef:
      name: app-db-credentials
      key: host
- name: POSTGRES_PASSWORD
  valueFrom:
    secretKeyRef:
      name: app-db-credentials
      key: password
- name: JWT_KEY
  valueFrom:
    secretKeyRef:
      name: app-db-credentials
      key: jwt_key
```

Five env vars are injected this way: `POSTGRES_SERVER_HOST`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, and `JWT_KEY`. The secret name (`app-db-credentials`) and key names are configurable via `values.yaml` under `database.secretName` and `database.keys.*`.

Mounting as a volume (alternative approach — not used here for credentials but used for Alertmanager config) would look like:
```yaml
volumes:
  - name: config
    secret:
      secretName: alertmanager-discord-config
volumeMounts:
  - name: config
    mountPath: /etc/alertmanager
    readOnly: true
```

---

### 50. No sensitive information (API keys, passwords, ssh keys, etc) is exposed in plain text in configuration files or manifests.

All credentials have been removed from git. Verification:

- `azure-k3s-cluster/myapp/values-dev.yaml`, `values-staging.yaml`, `values-prod.yaml` — contain only Vault path references and key name mappings. No actual credential values.
- `azure-k3s-cluster/manifests/argocd/apps/kube-prometheus-stack.yaml` — Grafana admin password references `grafana-admin-secret` K8s secret, not a hardcoded string.
- `azure-k3s-cluster/myapp/templates/database-secret.yaml` — only renders when `externalSecrets.enabled: false`. All environments have `externalSecrets.enabled: true`, so this template renders nothing.
- `azure-k3s-cluster/manifests/argocd/vault-clustersecretstore.yaml` — contains the Vault server URL but no token. The token lives in the `vault-token` K8s secret.
- GitHub Actions secrets (`DOCKERHUB_TOKEN`, `ARGOCD_AUTH_TOKEN`) — stored in GitHub's encrypted secrets store, never in the repo.

---

### 51. Appropriate namespaces are created for different components of the application.

| Namespace | Contents |
|---|---|
| `app-dev` | frontend + backend deployments (development) |
| `app-staging` | frontend + backend deployments (staging) |
| `app-prod` | frontend + backend deployments (production) |
| `monitoring` | Prometheus, Grafana, Alertmanager, Loki, node-exporter |
| `elastic` | Elasticsearch, Kibana, Logstash, Filebeat, ES exporter |
| `argocd` | ArgoCD server, controller, image updater |
| `external-secrets` | External Secrets Operator |
| `ingress-nginx` | ingress-nginx controller |

App namespaces are created by the Helm chart (`azure-k3s-cluster/myapp/templates/namespace.yaml`). The ArgoCD AppProject (`azure-k3s-cluster/manifests/argocd/bootstrap/project.yaml`) explicitly whitelists all of these as valid deployment targets.

---

### 52. Student can walk through the process for debugging a pod stuck in a CrashLoopBackOff state and describe the commands used and what to look for.

CrashLoopBackOff means the container keeps starting and crashing. Kubernetes applies an exponential backoff (10s, 20s, 40s... up to 5 minutes) between restart attempts.

**Debugging steps:**

```bash
# 1. Identify the pod and confirm CrashLoopBackOff
kubectl get pods -n app-prod

# 2. Check restart count and last exit reason
kubectl describe pod <pod-name> -n app-prod
# Look for: Last State (exit code), Events section at the bottom

# 3. Get logs from the crashed container
kubectl logs <pod-name> -n app-prod
# If the container exited too fast and you missed it:
kubectl logs <pod-name> -n app-prod --previous

# 4. Check if the issue is a missing secret
kubectl describe pod <pod-name> -n app-prod | grep -A5 "Warning"
# "secret not found" or "key not found" errors appear in events

# 5. Check if the image exists and pulled successfully
kubectl describe pod <pod-name> | grep -A3 "Image"
```

**Common root causes and fixes:**
- **Missing secret** — the ExternalSecret hasn't synced yet. Check: `kubectl get externalsecret -n app-prod`. Fix: force sync or create the secret manually.
- **DB connection refused** — backend can't reach PostgreSQL. Check POSTGRES_SERVER_HOST env var value, verify Azure PostgreSQL is running.
- **OOMKilled** — memory limit too low. Check: `kubectl describe pod | grep OOMKilled`. Fix: increase `memory.limits` in values.
- **Application bug** — check the logs for a stack trace. Fix: roll back to previous image tag.

---

### 53. Student can explain how to diagnose and resolve a situation where pods are stuck in a Pending state due to insufficient cluster resources.

```bash
# 1. See the pod is Pending
kubectl get pods -n app-prod

# 2. Describe to get the scheduler's reason
kubectl describe pod <pod-name> -n app-prod
# Look for Events like:
# "Insufficient cpu" or "Insufficient memory"
# "0/1 nodes are available: 1 Insufficient cpu"

# 3. Check current node resource usage
kubectl top nodes
kubectl describe node <node-name>
# Look for "Allocated resources" section — shows total requested vs capacity

# 4. Check what's consuming resources
kubectl top pods --all-namespaces --sort-by=cpu
```

**Resolution options:**
- **Reduce the pending pod's requests** — lower `resources.requests.cpu/memory` in values if the current values are over-estimated
- **Scale down other workloads** — if the cluster is over-subscribed, reduce replicas of non-critical workloads
- **Resize the node pool** — for AKS: `az aks scale --resource-group rg-aware-moray --name cluster-maximum-snail --node-count 2`
- **Enable cluster autoscaler** — AKS can automatically add nodes when pods are unschedulable

The `PodStuckPending` alert (`kube-prometheus-stack.yaml` line 106) fires after 5 minutes in Pending state, providing proactive notification before manual intervention is needed.

---

### 54. Folder structure logically separates manifests, scripts, CI/CD configurations and other project related files.

```
cluster-chronicles/
├── .github/workflows/        # CI/CD — GitHub Actions workflow
├── azure-k3s-cluster/
│   ├── *.tf                  # Terraform — infrastructure as code
│   ├── manifests/
│   │   ├── argocd/
│   │   │   ├── apps/         # ArgoCD Application manifests (one per deployed component)
│   │   │   └── bootstrap/    # Bootstrap resources (AppProject, RBAC)
│   │   └── monitoring-addons/ # Grafana dashboards, ServiceMonitors, Kibana import job
│   └── myapp/                # Application Helm chart
│       ├── templates/        # Kubernetes resource templates
│       └── values*.yaml      # Per-environment configuration
├── backend/                  # Go application source
├── frontend/                 # React application source
├── scripts/                  # Shell scripts (alertmanager secret creation)
└── README.md
```

---

### 55. The README file contains a clear project overview, setup instructions, and usage guide.

`README.md` covers: project overview, full tech stack table, ASCII architecture diagram showing all data flows (metrics, logging, alerting, GitOps, secrets), prerequisites, step-by-step setup (Terraform → kubeconfig → ArgoCD → one-time secrets → bootstrap), access commands for all tools (Grafana, Prometheus, Kibana, ArgoCD), complete alert rules reference table, CI/CD pipeline description with GitHub Actions secrets list, secret management section explaining the Vault → ExternalSecrets flow with rotation instructions, persistent storage explanation, API endpoints, and stop/start/teardown commands with cost information.

---

### 56. The code is well-organized, properly commented, and follows best practices for the chosen programming language(s).

**Go backend** (`backend/`):
- Package structure separates concerns: `api/` (HTTP handlers, middleware, router), `db/` (database connection, queries, migrations), `config/` (environment config loading), `metrics/` (Prometheus instrumentation), `utils/` (shared helpers)
- SQL migrations versioned in `packages/db/migrations/` using numbered up/down files
- Prometheus middleware in `metrics/metrics.go` cleanly separates instrumentation from business logic
- Config loaded from environment variables at startup (`packages/config/config.go`) — no hardcoded values
- Tests in `backend/tests/` covering ping, register, and login flows

**Helm chart** (`azure-k3s-cluster/myapp/`):
- Single `deployment.yaml` rendering both frontend and backend keeps the templates DRY
- `_helpers.tpl` centralises name generation, label generation, and selector labels — used consistently everywhere
- Values files follow a clear override hierarchy: `values.yaml` (defaults) → `values-<env>.yaml` (overrides)
- Templates are guarded by feature flags (`{{- if .Values.ingress.enabled }}`, `{{- if .Values.externalSecrets.enabled }}`) keeping the chart flexible without dead code

**Infrastructure** (`azure-k3s-cluster/*.tf`):
- Resources split by concern: `main.tf` (AKS), `argocd.tf` (ArgoCD Helm), `monitoring.tf`, `managed-postgres.tf`, `logs-storage.tf`
- Variables with defaults and descriptions in `variables.tf` — no magic values in resource definitions

---

## Extra

---

### 57. Student can explain the purpose and process of integrating the image scanning tool into the CI/CD pipeline.

Image scanning catches known CVEs in container images before they reach the cluster. The tool (typically Trivy or Snyk) is run after the image is built and pushed to the registry. It scans the image layers against vulnerability databases.

Integration in a CI pipeline:
1. Build and push the image
2. Run the scanner against the pushed image tag
3. Set `exit-code: 1` to fail the build on CRITICAL/HIGH CVEs (gate), or `exit-code: 0` to report without blocking

A non-blocking scan (exit-code 0) is suitable early on — it surfaces vulnerabilities in CI logs without stopping deployments. Over time, gates can be tightened to block on CRITICAL findings, with exceptions for unfixable vulnerabilities (`ignore-unfixed: true`).

---

### 59. HPA configuration is demonstrated and described how it interacts with the frontend deployment.

The HPA for the frontend is enabled in `azure-k3s-cluster/myapp/values-prod.yaml` (`frontend.autoscaling.enabled: true`). The HPA object is rendered by `azure-k3s-cluster/myapp/templates/hpa.yaml` with:
- `minReplicas: 2` — the deployment always has at least 2 replicas (matching the startup requirement)
- `maxReplicas: 5`
- `targetCPUUtilizationPercentage: 70`

When `autoscaling.enabled: true`, the Deployment template omits the `replicas` field (`deployment.yaml` line 9: `{{- if not .Values.frontend.autoscaling.enabled }}`), handing replica control to the HPA. The ArgoCD Application has `ignoreDifferences` on `/spec/replicas` (`myapp-prod.yaml` lines 19–24) so ArgoCD doesn't fight the HPA by resetting the replica count on every sync.

The HPA reads CPU metrics from the metrics-server (installed by default on AKS). When average CPU across frontend pods exceeds 70%, it scales up by adding replicas. When load drops and stays below threshold, it scales back down to `minReplicas`.

---

### 60. Scaling behavior is demonstrated by showing the increase and decrease in the number of pods based on the load.

With the cluster running, generate load against the frontend:

```bash
# Start a load generator pod
kubectl run -i --tty load-generator --rm \
  --image=busybox:1.28 \
  --restart=Never \
  -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://myapp-frontend.app-prod.svc.cluster.local:3000; done"

# Watch HPA react in real time (in another terminal)
kubectl get hpa -n app-prod -w

# Also watch pods being added
kubectl get pods -n app-prod -w
```

As CPU climbs above 70%, the HPA increases the replica count toward 5. When the load generator is stopped and CPU drops, the HPA scales back down to 2 (with a default stabilisation window of 5 minutes to avoid flapping).

---

### 61. Student has implemented additional technologies, security enhancements and/or features beyond the core requirements.

- **HCP Vault + External Secrets Operator** — production-grade secret management replacing hardcoded values. Vault stores all app credentials; the operator syncs them to K8s secrets on a configurable refresh interval.
- **ArgoCD Image Updater** — watches Docker Hub for new image tags matching `regexp:^1\.0\.\d+$` and commits tag updates directly to the values files, closing the GitOps loop without requiring CI to push tags.
- **Loki + Promtail** — a second log aggregation stack alongside EFK. Loki is integrated as a Grafana datasource, enabling log querying with LogQL directly in Grafana dashboards without switching to Kibana.
- **Logstash pattern-based Discord alerting** — Logstash pipeline (`monitoring-addons/pipeline.yaml`) fires Discord webhook notifications in real time when log lines match `ERROR`, `Exception`, `CRITICAL`, or HTTP 5xx patterns — complementing Prometheus alerting with log-level event detection.
- **Discord alerting for Prometheus** — Alertmanager routes critical and warning alerts to separate Discord channels with structured messages including summary, description, severity, namespace, and pod.
- **PodDisruptionBudget** — `azure-k3s-cluster/myapp/templates/pdb.yaml` ensures at least 1 frontend and 1 backend pod remain available during voluntary disruptions (node maintenance, cluster upgrades).
- **ResourceQuota** — `azure-k3s-cluster/myapp/templates/resourcequota.yaml` caps total CPU and memory consumption per namespace, preventing a runaway deployment from starving other workloads.
- **Advanced Prometheus alert rules** — four rules beyond the mandatory set: `BackendHighLatencyP95` (p95 latency), `BackendErrorRateHigh` (5xx rate), `PodMemoryPressureAndRestarts` (combined memory + restart trend), `SustainedPodCPUHigh` (sustained CPU over 10 min).
