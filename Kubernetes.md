## What is Kubernetes

Kubernetes is an open-source platform for orchestrating containers (typically Docker containers). It manages the lifecycle, networking, and scheduling of containers to ensure they run efficiently and reliably.

---

## Kubernetes Architecture

### Nodes

Nodes in a Kubernetes cluster are Virtual Machines (VMs) or physical machines where Kubernetes runs your containers. There are two types of nodes:

- **Master Node**: Contains all the "control plane" services required to manage the cluster. It orchestrates workloads but typically does not run application containers.
- **Worker Nodes**: Run your application workloads. Each worker node can host multiple containers, depending on its resource constraints (memory, CPU, etc.).

![Kubernetes Nodes](https://raw.githubusercontent.com/huseyindeniz/gitops-lab/main/docs/images/k8s/k8s_nodes.svg)

**Additional Details**:
- **Kubelet**: Each node runs a Kubelet, an agent that ensures the containers described in PodSpecs are running and healthy.
- **Taints and Tolerations**: Used to control which Pods can be scheduled on a node. Taints apply to nodes, and tolerations apply to Pods, ensuring Pods are only scheduled on appropriate nodes.

---

### Pods and Deployments

#### Pods

Pods are the smallest unit in Kubernetes that you can deploy. They represent a single instance of a running process in the cluster and may contain one or more containers.

![Kubernetes Pods](https://raw.githubusercontent.com/huseyindeniz/gitops-lab/main/docs/images/k8s/k8s_pods.svg)

- **Sidecar Pattern**: Often, Pods contain "sidecar" containers alongside the main container to handle cross-cutting concerns such as logging, authentication, or service discovery.

#### Deployments

Deployments manage the lifecycle of Pods. They define the desired state for Pods and ensure the cluster maintains that state.

![Kubernetes Deployment](https://raw.githubusercontent.com/huseyindeniz/gitops-lab/main/docs/images/k8s/k8s_deployment.gif)

**Key Features**:
- **Declarative Approach**: Define how Pods should be deployed, which images to use, and how many replicas to run.
- **Rolling Updates**: Enable gradual rollout of new application versions, minimizing downtime.
- **Rollbacks**: Quickly revert to a previous deployment version if issues arise.

**Additional Details**:
- **Pod Lifecycle**: Pods transition through phases like Pending, Running, and Failed. Understanding these phases is crucial for debugging.
- **Init Containers**: Special containers that run before the main containers in a Pod to set up preconditions.
- **Replicas**: Deployments allow you to define the desired number of Pod replicas to ensure high availability.

---

## Application Configuration and Secrets

### ConfigMaps

ConfigMaps store non-sensitive configuration data in key-value pairs. They can be consumed by Pods as environment variables, command-line arguments, or configuration files.

### Secrets

Secrets are designed for sensitive data like passwords and tokens. They provide secure storage and access by encrypting the data.

**Key Differences**:
- Use ConfigMaps for application configuration.
- Use Secrets for sensitive information requiring encryption.

---

## Networking

### Services

A Service defines a logical set of Pods and provides a policy for accessing them. It acts as an internal load balancer within the cluster.

![Kubernetes Service](https://raw.githubusercontent.com/huseyindeniz/gitops-lab/main/docs/images/k8s/k8s_service.svg)

**Types of Services**:
- **ClusterIP**: Exposes the service on an internal IP accessible only within the cluster.
- **NodePort**: Exposes the service on each node’s IP at a static port.
- **LoadBalancer**: Exposes the service externally using a cloud provider’s load balancer.
- **ExternalName**: Maps the service to a DNS name.

### Ingresses

An Ingress exposes HTTP(S) routes to services, enabling external access to the cluster. It operates at Layer 7 (HTTP/HTTPS) and provides advanced routing capabilities.

![Kubernetes Ingress](https://raw.githubusercontent.com/huseyindeniz/gitops-lab/main/docs/images/k8s/k8s_ingress.svg)

**Additional Details**:
- **Ingress Controller**: Implements Ingress rules and acts as a specialized load balancer.
- **Routing**: Routes traffic based on URLs, headers, and other HTTP attributes.

---

## Object Management

### Namespaces

Namespaces provide isolation for cluster resources, useful for separating environments (e.g., dev, staging, production) or for managing resources by team.

### Labels and Selectors

Labels are key-value pairs attached to Kubernetes objects to categorize and organize resources. Selectors filter objects based on these labels.

**Types of Selectors**:
- **Equality-Based**: Matches objects where the label equals a specified value (`app=nginx`).
- **Set-Based**: Matches objects where the label is in a set of values (`env in (staging, production)`).

---

## Workloads

### Jobs

Jobs are used to manage short-lived, one-off tasks that need to be executed to completion. They ensure a specified number of Pods successfully complete their tasks and then terminate.

**Use Cases**:
- **Database Migrations**: Handle schema updates or data processing tasks.
- **Batch Processing**: Execute batch workloads that require completion.

**Additional Details**:
- **Single-Run Jobs**: Run a task once until successful completion.
- **Parallel Jobs**: Execute multiple Pods in parallel to speed up processing.

### CronJobs

CronJobs schedule Jobs to run at specified intervals or times, similar to traditional cron scheduling.

**Use Cases**:
- **Backups**: Perform periodic database or file backups.
- **Reports**: Generate daily or weekly reports automatically.

### StatefulSets

StatefulSets manage stateful applications that require persistent data storage or unique identities for each Pod. They ensure Pods maintain consistent network identities and storage across restarts.

**Use Cases**:
- **Databases**: Applications like PostgreSQL or Cassandra.
- **Distributed Systems**: Systems that rely on stable storage or networking.

**Additional Details**:
- Each Pod in a StatefulSet has a stable hostname and persistent storage.

### DaemonSets

DaemonSets ensure a copy of a Pod runs on all (or selected) nodes. They are commonly used for background system tasks.

**Use Cases**:
- **Monitoring**: Deploy logging or monitoring agents like Fluentd or Prometheus Node Exporter.
- **Node Maintenance**: Handle tasks like cleanup or resource collection.

---

## Storage Management

### Persistent Volumes (PVs)

Persistent Volumes provide storage resources that are independent of the lifecycle of Pods. They are provisioned either statically or dynamically.

**Key Features**:
- Decoupled from Pods to ensure data persists beyond Pod restarts.
- Configured with access modes (e.g., ReadWriteOnce, ReadOnlyMany).

### Persistent Volume Claims (PVCs)

PVCs are requests for storage resources made by users. They bind to PVs and allow Pods to use the requested storage.

**Key Features**:
- Ensure Pods receive the required storage capacity and type.
- Bind dynamically or statically to available PVs.

---

## Security and Policies

### RBAC (Role-Based Access Control)

RBAC controls access to resources in the cluster, ensuring users and services have only the permissions they need.

### Network Policies

Network Policies control how Pods communicate with each other and external endpoints, improving security.

---

## Best Practices

- **Resource Management**: Define resource requests and limits for Pods to prevent resource contention.
- **Probes**: Use liveness and readiness probes to monitor application health.
- **Security**: Avoid running containers as root and use RBAC to manage access.

---

## Commands

---

### Cluster Management

**Show Cluster Info**  
```bash  
kubectl cluster-info  
```

**Get Cluster Info in JSON or YAML**  
```bash  
kubectl cluster-info dump  
```

**List All Nodes**  
```bash  
kubectl get nodes  
```

**Show Current Context (Cluster/Namespace/User)**  
```bash  
kubectl config current-context  
```

**Switch Context**  
```bash  
kubectl config use-context {context-name}  
```

**View All Contexts**  
```bash  
kubectl config get-contexts  
```

---

### Namespace Management

**Show Namespaces**  
```bash  
kubectl get namespaces  
```

**Show Running Pods in a Namespace**  
```bash  
kubectl get pods -n {namespace}  
```

**Set a Default Namespace for Commands**  
```bash  
kubectl config set-context --current --namespace={namespace}  
```

---

### Pods Management

**List All Pods in All Namespaces**  
```bash  
kubectl get pods --all-namespaces  
```

**Show Running Pods with Wide Information**  
```bash  
kubectl get pods -o wide -n {namespace}  
```

**Describe a Pod**  
```bash  
kubectl describe pod {pod-name} -n {namespace}  
```

**Get Logs from a Pod**  
```bash  
kubectl logs {pod-name} -n {namespace}  
```

**View Pod Logs Continuously**  
```bash  
kubectl logs -f {pod-name} -n {namespace}  
```

**Execute a Command in a Pod**  
```bash  
kubectl exec -it {pod-name} -n {namespace} -- {command}  
```

**Delete a Pod**  
```bash  
kubectl delete pod {pod-name} -n {namespace}  
```

---

### Workloads Management

**List Deployments**  
```bash  
kubectl get deployments -n {namespace}  
```

**Scale a Deployment**  
```bash  
kubectl scale deployment {deployment-name} --replicas={number-of-replicas} -n {namespace}  
```

**Rollout Status of a Deployment**  
```bash  
kubectl rollout status deployment/{deployment-name} -n {namespace}  
```

**Undo a Deployment Rollout**  
```bash  
kubectl rollout undo deployment/{deployment-name} -n {namespace}  
```

**List Jobs**  
```bash  
kubectl get jobs -n {namespace}  
```

**List StatefulSets**  
```bash  
kubectl get statefulsets -n {namespace}  
```

**List DaemonSets**  
```bash  
kubectl get daemonsets -n {namespace}  
```

---

### Services and Networking

**List Services**  
```bash  
kubectl get services -n {namespace}  
```

**Port Forwarding**  
```bash  
kubectl port-forward {service-name} -n {namespace} {target-port}:{port}  
```

**List Events**  
```bash  
kubectl get events -n {namespace}  
```

**Show Cluster Events**  
```bash  
kubectl get events --all-namespaces  
```

---

### Resource Management

**Apply a Configuration**  
```bash  
kubectl apply -f {file.yaml}  
```

**Delete a Resource**  
```bash  
kubectl delete -f {file.yaml}  
```

**Dry Run Apply (Preview Changes)**  
```bash  
kubectl apply -f {file.yaml} --dry-run=client  
```

---

### Debugging and Monitoring

**Show Detailed Events for a Resource**  
```bash  
kubectl describe {resource-type}/{resource-name} -n {namespace}  
```

**Run a Debugging Pod**  
```bash  
kubectl run debug-pod --image=busybox --restart=Never -n {namespace}  
```

**Debug a Pod (Ephemeral Debug Container)**  
```bash  
kubectl debug pod/{pod-name} -n {namespace} --image=busybox  
```

**Get Resource Usage for Pods**  
```bash  
kubectl top pods -n {namespace}  
```

**Get Resource Usage for Nodes**  
```bash  
kubectl top nodes  
```

---

## References

- [Deploying ASP.NET Core Applications to Kubernetes - Part 1](https://andrewlock.net/deploying-asp-net-core-applications-to-kubernetes-part-1-an-introduction-to-kubernetes/)
