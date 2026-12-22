# 2026-12-22 — Kubernetes Namespaces, Helm, Monitoring and Troubleshooting

## 1. Kubernetes Namespaces

Today, I studied Kubernetes namespaces and how they organize resources within a cluster.

A namespace provides logical separation for Kubernetes resources.

### Using namespaces for different environments

Namespaces can be used to organize different application environments.

| Namespace | Purpose |
|---|---|
| `development` | Development workloads |
| `testing` | Testing workloads |
| `staging` | Pre-production workloads |
| `production` | Live application |
| `monitoring` | Prometheus and Grafana |

I learned that I can deploy similar applications using the same resource names in different namespaces.

For example, I can have `fleetops-deployment` in both `development` and `production`.

Kubernetes distinguishes these resources based on their namespaces.

### Default namespace

When I don't specify a namespace in a kubectl command, Kubernetes uses the `default` namespace.

```bash
kubectl get pods
```

To retrieve resources from a particular namespace:

```bash
kubectl get pods -n monitoring
```

To retrieve resources across all namespaces:

```bash
kubectl get pods -A
```

### Creating and deleting namespaces

```bash
kubectl create namespace development
kubectl delete namespace development
```

Deleting a namespace also deletes its namespaced resources. Persistent storage and cluster-scoped resources require separate consideration.

**Important:** Namespaces provide logical separation, not complete security isolation. RBAC, Network Policies and Resource Quotas provide additional controls.

---

## 2. Helm and Kubernetes Application Management

I continued using Helm to manage applications and infrastructure within my Kubernetes cluster.

Helm is a Kubernetes package manager that allows me to install, upgrade, configure and uninstall applications using Helm charts.

### Helm charts

A Helm chart packages Kubernetes resource templates and configuration defaults.

A `values.yaml` file allows me to customize those templates without manually modifying every Kubernetes manifest.

### Installing a local chart

I previously experienced connectivity problems accessing the Prometheus Community Helm repository.

To work around this, I downloaded the chart directly from its OCI registry:

```bash
helm pull oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack --version 96.7.0
```

This downloaded:

```text
kube-prometheus-stack-96.7.0.tgz
```

I used the local archive for installation:

```bash
helm install fleetops-monitoring kube-prometheus-stack-96.7.0.tgz \
  --namespace monitoring \
  --create-namespace \
  --values values.yaml
```

### Helm releases

A Helm release is an installed instance of a chart.

My releases included:

- `fleetops` in the `default` namespace.
- `fleetops-monitoring` in the `monitoring` namespace.

Helm releases are namespace-scoped.

To list releases across namespaces:

```bash
helm list -A
```

To uninstall FleetOps:

```bash
helm uninstall fleetops -n default
```

To uninstall monitoring:

```bash
helm uninstall fleetops-monitoring -n monitoring
```

Uninstalling a Helm release removes Helm-managed resources, but persistent volumes may remain depending on their retention and deletion behavior.

---

## 3. Deploying Prometheus and Grafana

I continued the monitoring implementation in FleetOps using `kube-prometheus-stack`.

### Components

| Component | Responsibility |
|---|---|
| Prometheus | Collects and stores time-series metrics |
| Grafana | Visualizes metrics through dashboards |
| Alertmanager | Manages alert notifications |
| Prometheus Operator | Manages Prometheus resources |
| Node Exporter | Exposes node-level metrics |
| kube-state-metrics | Exposes Kubernetes object-state metrics |

### Prometheus architecture

Prometheus uses a pull-based monitoring approach.

The general flow:

1. Applications and exporters expose metrics endpoints.
2. Prometheus discovers those endpoints.
3. Prometheus periodically scrapes the endpoints.
4. Metrics are stored as time-series data.
5. Grafana queries Prometheus to visualize the metrics.

I also learned about two Prometheus Operator resources:

- `ServiceMonitor`: Discovers metrics through Kubernetes Services.
- `PodMonitor`: Discovers metrics directly from pods.

For FleetOps, ServiceMonitor is a suitable approach because the application already has a Kubernetes Service.

I decided not to spend time writing PromQL queries today because my immediate focus was understanding and completing the monitoring infrastructure.

---

## 4. Accessing Prometheus and Grafana Locally

The monitoring services were deployed as ClusterIP services.

ClusterIP services are accessible inside the Kubernetes cluster by default.

I used Kubernetes port forwarding to access their interfaces from my local machine.

### Checking monitoring services

```bash
kubectl get svc -n monitoring
```

The actual services identified were:

- `fleetops-monitoring-grafana`
- `fleetops-monitoring-kube-p-prometheus`

### Prometheus port forwarding

```bash
kubectl port-forward -n monitoring \
  svc/fleetops-monitoring-kube-p-prometheus 9090:9090
```

Access:

http://localhost:9090

### Grafana port forwarding

```bash
kubectl port-forward -n monitoring \
  svc/fleetops-monitoring-grafana 3000:80
```

Access:

http://localhost:3000

Both commands must run in separate terminal sessions.

### Grafana credentials

Default username:

```text
admin
```

Retrieve the actual configured password:

```bash
kubectl get secret -n monitoring fleetops-monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d
```

---

## 5. Troubleshooting the Failed Helm Deployment

This was an important part of today's practical work.

While reinstalling the monitoring stack, Helm encountered an error when trying to retrieve the Kubernetes API server's OpenAPI schema.

### The error encountered

```text
E1222 ... round_tripper.go:63]
CancelRequest not implemented by *kube.RetryingRoundTripper

Unexpected error when reading response body
err="context deadline exceeded (Client.Timeout or context cancellation while reading body)"

Error: INSTALLATION FAILED:
unable to build kubernetes objects from release manifest:

error validating data:
failed to download openapi:
unexpected error when reading response body.

Original error:
net/http: request canceled (Client.Timeout while reading body)
```

### Understanding the error

Helm renders Kubernetes manifests from the chart and validates them against the Kubernetes API schema.

During this process, Helm attempted to retrieve the API server's OpenAPI schema but timed out while reading the response.

This meant the installation failed before Helm could complete the deployment.

It did not automatically mean that the chart was invalid or that the Kubernetes cluster was completely unavailable.

### Step 1: Verify Kubernetes nodes

I ran:

```bash
kubectl get nodes
```

The output showed three healthy nodes:

| Node | Role | Status |
|---|---|---|
| `i-0489a4aba37fa1768` | Worker | Ready |
| `i-09a9c177fc8d06695` | Worker | Ready |
| `i-0f12ab7a8bfc3e057` | Control Plane | Ready |

All three nodes were running Kubernetes v1.37.4.

**Finding:** The cluster was reachable and all nodes were Ready.

### Step 2: Verify Kubernetes API server readiness

I executed:

```bash
kubectl get --raw='/readyz?verbose'
```

The API server returned successful checks, including:

- API server ping.
- etcd.
- etcd readiness.
- Informer synchronization.
- API registration.
- OpenAPI controllers.
- Shutdown checks.

The final output was:

```text
readyz check passed
```

**Finding:** The Kubernetes API server passed its readiness checks.

### Step 3: Narrow down the problem

After checking the nodes and API server readiness, I established that:

- The Kubernetes cluster was reachable.
- All three nodes were Ready.
- The API server readiness checks passed.
- Helm's earlier failure occurred while retrieving the OpenAPI schema.

The remaining issue needed further investigation around OpenAPI response retrieval and client connectivity.

### Step 4: Proposed Helm workaround

One suggested approach was to bypass Helm's client-side OpenAPI validation and increase the installation timeout:

```bash
helm install fleetops-monitoring kube-prometheus-stack-96.7.0.tgz \
  --namespace monitoring \
  --create-namespace \
  --values values.yaml \
  --disable-openapi-validation \
  --timeout 10m \
  --wait
```

`--disable-openapi-validation` skips Helm's local OpenAPI validation. It does not disable Kubernetes API-server validation.

`--timeout 10m` allows more time for installation operations.

This was a proposed workaround, not a confirmed fix. The deployment still needed to be verified after running the command.

### Troubleshooting lessons

This exercise reinforced several important troubleshooting principles:

1. Don't immediately assume a Helm installation failure means the chart is invalid.
2. Check whether Kubernetes nodes are healthy.
3. Verify API server readiness.
4. Understand which stage of deployment failed.
5. Distinguish between cluster health, API connectivity and Helm client-side validation.
6. Don't repeatedly reinstall without investigating the underlying error.

---

## 6. Important Kubernetes and Helm Commands

| Command | Purpose |
|---|---|
| `kubectl get nodes` | Lists cluster nodes |
| `kubectl get pods` | Lists pods in the current namespace |
| `kubectl get pods -n monitoring` | Lists monitoring pods |
| `kubectl get pods -A` | Lists pods across all namespaces |
| `kubectl get svc -n monitoring` | Lists monitoring services |
| `kubectl get --raw='/readyz?verbose'` | Checks API server readiness |
| `helm list -A` | Lists releases across namespaces |
| `helm uninstall fleetops -n default` | Uninstalls FleetOps |
| `helm uninstall fleetops-monitoring -n monitoring` | Uninstalls monitoring |
| `kubectl port-forward` | Forwards a local port to a Kubernetes resource |

---

## 7. FleetOps: Next Implementation Steps

I will continue using FleetOps as my practical DevOps learning environment.

The next improvements are:

1. **Application observability:** Expose FleetOps application metrics and configure a ServiceMonitor.
2. **Grafana dashboards:** Visualize application and cluster health.
3. **Frontend development:** Build a proper frontend and integrate it with the existing NestJS API.
4. **Kubernetes deployment:** Deploy the frontend and configure routing through Ingress.
5. **Reliability:** Explore autoscaling, resource requests and limits, health checks and failure recovery.
6. **Security:** Improve RBAC, Network Policies, Secrets management and container security.

## 8. Final Reflection

Today's session was primarily about consolidating knowledge and continuing the FleetOps implementation.

I strengthened my understanding of Kubernetes namespaces, environment separation, Helm release management and Prometheus/Grafana deployment.

I also gained practical troubleshooting experience by investigating a failed Helm installation, verifying Kubernetes node health and checking API server readiness.

My approach going forward is to build with a purpose, understand the architecture and use tools to solve actual engineering problems rather than adding complexity for its own sake.