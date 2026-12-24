# Kubernetes Cross-Namespace Communication and CoreDNS

**Date:** December 24, 2026  
**Project:** FleetOps  
**Learning duration:** Approximately 40 minutes

## 1. Understanding Kubernetes Namespaces

I learned that Kubernetes namespaces provide logical separation of resources within a Kubernetes cluster. They do not create separate Kubernetes clusters.

In my FleetOps environment, I can have:

- `default`: FleetOps API and PostgreSQL.
- `monitoring`: Prometheus and Grafana.
- `kube-system`: Kubernetes infrastructure components such as CoreDNS and Cilium.

All these namespaces share the same Kubernetes control plane and underlying worker nodes.

### Key takeaway
Namespaces organize and isolate resources logically, but they do not provide complete infrastructure or network isolation.

## 2. Communication Between Namespaces

I learned that Kubernetes Services allow applications running in different namespaces to communicate.

A Service provides a stable network endpoint for accessing application pods. It is not restricted to communication within its own namespace.

For example, Prometheus running in `monitoring` can communicate with the FleetOps API running in `default`.

The Kubernetes Service DNS format is:

```text
service-name.namespace.svc.cluster.local
```

For FleetOps:

```text
fleetops.default.svc.cluster.local
```

A pod can use a short Service name when communicating within its own namespace. For cross-namespace communication, it can use the namespace-qualified DNS name.

## 3. Understanding CoreDNS

I learned that CoreDNS is Kubernetes' internal DNS system responsible for resolving Kubernetes Service names.

Instead of applications relying on hardcoded IP addresses, they can use DNS names to locate Services.

The communication process:

1. A pod requests access to a Kubernetes Service using its DNS name.
2. CoreDNS resolves the Service name to its ClusterIP.
3. Kubernetes networking routes the traffic through the Service to one of its ready backend pods.
4. The destination application processes the request and responds.

### Key distinction

- **Service:** Provides a stable endpoint for accessing application pods.
- **CoreDNS:** Resolves Service DNS names into IP addresses.
- **Kubernetes networking:** Delivers traffic to the destination.

## 4. Practical Application to FleetOps Monitoring

This knowledge is important for my monitoring architecture.

My intended architecture:

- FleetOps API runs in the `default` namespace.
- Prometheus runs in the `monitoring` namespace.
- FleetOps exposes an application metrics endpoint.
- A ServiceMonitor allows Prometheus to discover the FleetOps Service.
- Prometheus scrapes the metrics endpoint.

This demonstrates how Kubernetes supports communication between independently organized application and monitoring workloads within the same cluster.

## 5. Important Considerations

Cross-namespace communication can still be restricted by:

- Kubernetes NetworkPolicies.
- CNI networking rules.
- Incorrect Service selectors.
- Incorrect ports and target ports.

A Service does not automatically guarantee that communication will succeed.

## 6. Summary of Learning

Today I strengthened my understanding of:

1. Kubernetes namespaces and logical resource separation.
2. The distinction between namespaces and Kubernetes clusters.
3. How Services enable communication across namespaces.
4. Kubernetes Service DNS naming conventions.
5. How CoreDNS resolves Service names.
6. How Prometheus can communicate with FleetOps across namespaces.

## 7. Next Learning Objectives

- Deploy and verify the kube-prometheus-stack using Helm.
- Understand how Prometheus discovers application endpoints.
- Configure a ServiceMonitor for FleetOps.
- Verify that Prometheus successfully scrapes FleetOps application metrics.
- Explore Grafana dashboards and alerting.

---

**Reflection:** Although today's session lasted approximately 40 minutes, I focused on understanding the networking and service-discovery concepts behind Kubernetes rather than simply executing commands. This knowledge will help me troubleshoot and operate FleetOps more confidently.