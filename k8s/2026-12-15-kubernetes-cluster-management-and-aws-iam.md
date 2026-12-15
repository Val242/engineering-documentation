# 2026-12-15 — Kubernetes Cluster Management, kOps, kubectl & AWS IAM

## 1. Understanding kubeconfig

I learned that the `kubeconfig` file allows tools such as `kubectl` and Helm to communicate with a Kubernetes cluster.

It contains information such as:
- Kubernetes API server endpoint.
- Cluster certificate authority data.
- User authentication configuration.
- Cluster and user contexts.

The kubeconfig file does not run or control the Kubernetes control plane. It provides the connection and authentication configuration needed by clients to communicate with the API server.

### How communication works

1. I execute a command using `kubectl`.
2. kubectl reads my kubeconfig file.
3. It identifies the cluster API endpoint and authentication method.
4. It sends a request to the Kubernetes API server.
5. The API server authenticates and authorizes the request.
6. The control plane processes the operation.

**Important:** Any machine can potentially communicate with my cluster if it has kubectl, valid authentication credentials, network access to the API server and sufficient authorization.

## 2. Understanding `--admin` in kOps

I learned that when I execute:

```bash
kops export kubeconfig \
  --name=cluster.k8s.local \
  --state=s3://fleetops-kops-state \
  --admin
```

The `--admin` flag exports an administrative kubeconfig.

This gives my local Kubernetes client administrative access to the cluster, subject to the cluster's authorization configuration.

I also understood the distinction between:

- **Authentication:** Establishing who is making a request.
- **Authorization:** Determining what that identity is allowed to do.

For security, administrative credentials should be protected and not used unnecessarily for ordinary application operations.

## 3. AWS IAM vs Kubernetes Authentication

I learned that AWS IAM and Kubernetes authentication/authorization serve different purposes.

### AWS IAM

My local machine authenticates to AWS using IAM credentials.

This allows me to interact with AWS services and provision infrastructure through tools such as:

- AWS CLI
- Terraform
- kOps

The actual operations I can perform depend on my IAM permissions.

### Kubernetes access

Once the cluster exists, kubeconfig allows my local tools to communicate with its API server.

Kubernetes authorization determines what I can do inside the cluster.

**Key distinction:**

- IAM credentials → Access to AWS resources.
- Kubeconfig → Kubernetes connection and authentication configuration.
- Kubernetes RBAC → Permissions within Kubernetes.

My local machine can therefore serve as an administration workstation without requiring me to SSH into the control-plane machine for ordinary Kubernetes operations.

## 4. Difference Between kOps and kubectl

I learned that these tools have different responsibilities.

### kOps

kOps is a Kubernetes cluster lifecycle management tool.

It helps me:
- Create Kubernetes clusters.
- Configure cluster infrastructure.
- Update cluster configurations.
- Validate cluster health.
- Delete clusters.

Examples:

```bash
kops create cluster
kops update cluster
kops validate cluster
kops delete cluster
```

### kubectl

kubectl is the Kubernetes command-line client.

It allows me to interact with the Kubernetes API server and manage resources such as:

- Pods
- Deployments
- Services
- Ingress
- ConfigMaps
- Secrets

Examples:

```bash
kubectl get nodes
kubectl get pods
kubectl get services
kubectl apply -f deployment.yaml
kubectl describe pod <pod-name>
```

**My understanding:** kOps provisions and manages the Kubernetes environment, while kubectl operates resources within that environment.

## 5. Difference Between Amazon EKS and kOps

I further understood the operational differences between EKS and kOps.

### Amazon EKS

Amazon EKS is a managed Kubernetes service.

AWS manages the Kubernetes control plane, including:
- Kubernetes API server.
- etcd.
- Control-plane availability.
- Much of the control-plane maintenance.

I still manage workloads, permissions, networking choices and compute configuration, depending on the compute model.

### kOps

kOps helps me provision and manage my own Kubernetes cluster on AWS.

However, I have more operational responsibility for:
- Control-plane configuration.
- Worker nodes.
- Cluster infrastructure.
- Networking.
- Cluster maintenance and upgrades.

| Area | EKS | kOps |
|---|---|---|
| Control plane | AWS managed | User manages through kOps |
| etcd | AWS managed | User manages |
| Worker nodes | Depends on compute model | User manages |
| Infrastructure control | More abstracted | More direct |
| Operational responsibility | Lower for control plane | Higher |

**My conclusion:** EKS reduces control-plane operational overhead, while kOps gives me more direct exposure to Kubernetes infrastructure and cluster management.

For FleetOps, I decided to continue using kOps rather than introduce EKS because I want to maintain my learning momentum and avoid unnecessary provisioning overhead and costs.

## 6. Terraform Infrastructure Cleanup

I also worked on removing my experimental EKS infrastructure.

After removing the EKS and VPC module declarations from `main.tf`, I executed:

```bash
terraform apply
```

Terraform identified resources that were no longer declared in the configuration and planned to destroy them.

The plan included:

- EKS cluster security group.
- Private subnet.
- VPC.

The plan showed:

```text
Plan: 0 to add, 0 to change, 3 to destroy.
```

This helped reinforce an important Terraform concept:

**Terraform compares the desired infrastructure declared in the configuration with the resources it tracks in its state.**

When previously managed resources are removed from the configuration, Terraform generally plans to destroy them.

However, the resources must actually be deleted successfully before I can consider the cleanup complete.

## 7. Troubleshooting the AWS DNS/Network Error

During Terraform destruction, I encountered:

```text
Error: deleting ENIs using Security Group

dial tcp: lookup ec2.us-east-1.amazonaws.com:
no such host
```

This indicated that Terraform could not resolve the AWS EC2 API hostname.

I investigated the problem using three commands.

### DNS resolution

```bash
nslookup ec2.us-east-1.amazonaws.com
```

The command successfully returned an IP address.

This confirmed that DNS resolution was working at the time of the test.

### Internet connectivity test

```bash
ping google.com
```

I did not obtain a useful result from this test.

### HTTPS connectivity test

```bash
curl -I https://ec2.us-east-1.amazonaws.com
```

The endpoint returned:

```text
HTTP/1.1 400 Bad Request
Server: AmazonEC2
```

This was actually a successful connectivity test.

The HTTP 400 response indicated that the AWS server was reachable but the request did not contain the parameters and authentication required for a valid EC2 API operation.

### Troubleshooting conclusion

I established that:
- DNS resolution was working during the later test.
- My machine could establish an HTTPS connection to the AWS EC2 endpoint.
- The earlier Terraform error was consistent with a temporary DNS or network interruption.

The successful connectivity tests do not prove that Terraform has completed the infrastructure cleanup. The remaining AWS resources still need to be verified.

---

## Key Takeaways

1. Kubeconfig provides the connection and authentication configuration for Kubernetes clients.
2. `--admin` exports administrative Kubernetes access.
3. AWS IAM and Kubernetes RBAC have different responsibilities.
4. kOps manages Kubernetes cluster infrastructure and lifecycle.
5. kubectl communicates with the Kubernetes API server to manage cluster resources.
6. EKS is a managed Kubernetes service, whereas kOps gives me more direct responsibility for cluster operations.
7. Terraform can plan infrastructure destruction when resources are removed from its configuration.
8. DNS resolution and HTTPS connectivity are separate things to investigate when troubleshooting AWS API communication.
9. A successful HTTP response from an AWS endpoint does not necessarily mean an authenticated AWS API operation succeeded.

**Today's reflection:** I did not spend the entire session provisioning infrastructure, but I developed a better understanding of how Kubernetes administration works, how local machines communicate with remote clusters, how AWS IAM fits into the picture, and how to investigate infrastructure cleanup failures.

Understanding the infrastructure is just as important as knowing how to deploy applications on it.