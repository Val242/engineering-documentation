# 2026-12-19 — FleetOps: Kubernetes Monitoring with Prometheus, Grafana and Helm

## 1. Objective

Today's objective was to integrate Prometheus and Grafana into the existing FleetOps Kubernetes cluster to introduce infrastructure and application monitoring.

Initially, I considered provisioning two additional EC2 instances to host Prometheus and Grafana. However, I wanted to understand whether there was a more Kubernetes-native approach.

Through research and experimentation, I explored deploying the monitoring stack directly into the existing Kubernetes cluster.

## 2. Understanding Helm as a Kubernetes Package Manager

I explored Helm and its role in deploying Kubernetes applications.

Key concepts learned:

- Helm is a package manager for Kubernetes.
- Helm charts package Kubernetes resource templates and their default configurations.
- A chart can be downloaded and deployed without manually writing all its Kubernetes manifests.
- The `values.yaml` file allows users to customize chart configurations.
- Helm renders the templates using the supplied values and deploys the resulting resources into Kubernetes.

### Practical implementation

I attempted to add the Prometheus Community Helm repository:

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts
```

The operation failed because my machine could not establish a TCP connection to GitHub Pages over HTTPS (port 443).

I investigated the connectivity issue using PowerShell's `Test-NetConnection`.

Instead of relying on the traditional Helm repository, I explored Helm's OCI distribution support.

I successfully downloaded the `kube-prometheus-stack` chart:

```bash
helm pull oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack \
  --version 96.7.0
```

This produced the local archive:

`kube-prometheus-stack-96.7.0.tgz`

This demonstrated that Helm charts can be distributed through OCI registries as well as traditional chart repositories.

## 3. Deploying kube-prometheus-stack

I explored deploying the `kube-prometheus-stack` chart into the existing Kubernetes cluster.

The stack includes:

- Prometheus
- Grafana
- Alertmanager
- Prometheus Operator
- Node Exporter
- kube-state-metrics

I also learned the importance of configuring Helm commands correctly depending on the terminal environment.

My initial multiline command used PowerShell's backtick syntax in Git Bash. Consequently, the Helm release was installed into the `default` namespace instead of `monitoring`.

I identified the issue, removed the incorrectly placed monitoring release and corrected the command using Bash's backslash line continuation.

I also encountered a missing `values.yaml` file and explored creating a custom configuration for the monitoring stack.

### Planned initial configuration

| Component | Configuration |
|---|---|
| Namespace | monitoring |
| Prometheus retention | 3 days |
| Prometheus storage | 8Gi |
| Grafana storage | 2Gi |
| Alertmanager storage | 2Gi |
| Storage class | kops-csi-1-21 |
| External exposure | Not initially required |

The configuration also includes resource requests and limits to control the monitoring stack's resource consumption.

**Installation status:** The OCI chart was downloaded successfully. The final successful deployment of the monitoring stack and readiness of its pods still need to be verified.

## 4. Understanding Kubernetes Namespaces

I revisited namespaces and their importance in Kubernetes architecture.

Namespaces provide logical organization of Kubernetes resources within a cluster.

I related this to the current FleetOps architecture:

- `default`: FleetOps API and PostgreSQL workloads.
- `monitoring`: Prometheus, Grafana and supporting monitoring components.
- `kube-system`: Kubernetes infrastructure components such as CoreDNS and Cilium.

I also learned that namespaces provide logical separation, but do not automatically prevent communication between workloads.

For example, a workload in the monitoring namespace can communicate with a Service in the default namespace using its fully qualified DNS name:

```text
fleetops.default.svc.cluster.local
```

I also explored the distinction between namespaced resources and cluster-scoped resources.

## 5. Understanding Prometheus Monitoring Architecture

I explored how Prometheus monitors applications that run in different Kubernetes Deployments and namespaces.

An important concept learned is that Prometheus uses a pull-based monitoring model.

The general process:

1. An application exposes metrics through an HTTP endpoint.
2. Prometheus discovers the endpoint.
3. Prometheus periodically sends HTTP requests to scrape metrics.
4. The metrics are stored as time-series data.
5. Grafana queries Prometheus and visualizes the collected information.

I also learned that installing kube-prometheus-stack does not automatically instrument my NestJS application.

FleetOps must expose an appropriate metrics endpoint before Prometheus can collect application-specific metrics.

### Prometheus Operator resources

I explored two important custom resources introduced by Prometheus Operator:

**ServiceMonitor**

- Discovers Kubernetes Services using label selectors.
- Defines the endpoint and configuration Prometheus should scrape.
- Useful when an application exposes its metrics through a Kubernetes Service.

**PodMonitor**

- Discovers pods directly using label selectors.
- Allows Prometheus to scrape pod endpoints without requiring a Kubernetes Service for discovery.

I identified ServiceMonitor as a suitable approach to investigate for FleetOps because the application already has a Kubernetes Service.

## 6. Understanding Metrics and PromQL

I explored how to query the metrics collected by Prometheus.

Some example queries I learned to use include:

### Node CPU utilization

```promql
100 - (
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  ) * 100
)
```

### Node memory utilization

```promql
100 * (
  1 - (
    node_memory_MemAvailable_bytes /
    node_memory_MemTotal_bytes
  )
)
```

### Running Kubernetes pods

```promql
sum(kube_pod_status_phase{phase="Running"})
```

### FleetOps available replicas

```promql
kube_deployment_status_replicas_available{
  namespace="default",
  deployment="fleetops-deployment"
}
```

These queries help monitor node utilization, pod states and FleetOps deployment availability.

## 7. Accessing Monitoring Interfaces

I explored accessing Prometheus and Grafana through a web browser.

Two approaches were discussed:

**Kubernetes port forwarding**

- Grafana: `localhost:3000`
- Prometheus: `localhost:9090`

**NGINX Ingress Controller**

I also explored using the existing NGINX Ingress Controller to expose Grafana and potentially Prometheus through additional Ingress resources.

The proposed architecture uses the existing ingress controller to route requests to the appropriate Kubernetes Services.

Grafana should be protected with authentication and HTTPS. Prometheus should remain internal initially or be protected if exposed.

## 8. Key Concepts Learned Today

Today's work helped reinforce the following concepts:

1. Helm charts allow reusable Kubernetes application deployments.
2. Helm supports chart distribution through OCI registries.
3. `values.yaml` customizes chart deployments.
4. Kubernetes namespaces organize workloads into logical groups.
5. Kubernetes Services provide stable network endpoints.
6. Kubernetes workloads can communicate across namespaces.
7. Prometheus uses a pull-based metrics collection model.
8. Prometheus Operator uses ServiceMonitor and PodMonitor custom resources.
9. Grafana visualizes metrics collected and stored by Prometheus.
10. Kubernetes monitoring can run inside an existing cluster without provisioning dedicated EC2 instances.

## 9. Next Steps

The following tasks remain for the next working session:

- [ ] Verify the final Helm installation.
- [ ] Confirm all monitoring pods are running and ready.
- [ ] Inspect monitoring Services and PersistentVolumeClaims.
- [ ] Access Grafana and Prometheus through the browser.
- [ ] Explore the existing Prometheus targets.
- [ ] Understand how the Prometheus Operator selects ServiceMonitors and PodMonitors.
- [ ] Instrument the FleetOps NestJS application with application-level metrics.
- [ ] Configure a ServiceMonitor for FleetOps.
- [ ] Build a Grafana dashboard for FleetOps and Kubernetes metrics.
- [ ] Explore exposing Grafana through the existing NGINX Ingress Controller.

---

## Reflection

Today's session was challenging, particularly because of network connectivity issues, Helm installation errors and the need to understand how different Kubernetes resources interact.

However, the objective was not simply to install Prometheus and Grafana. It was to understand the architecture behind the monitoring stack.

I initially considered creating separate EC2 instances, but through research I discovered how Kubernetes can host monitoring infrastructure as workloads within the existing cluster.

I am deliberately trying to understand the technologies I use rather than blindly copying commands or configurations.

**Learning principle: Don't vibe code what you don't know.**

The goal is to become comfortable explaining, troubleshooting and independently implementing the infrastructure behind my projects.