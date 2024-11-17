## What is Argo Rollouts?

Argo Rollouts is a Kubernetes controller and set of Custom Resource Definitions (CRDs) that provide advanced deployment capabilities, including blue-green deployments, canary releases, canary analysis, experimentation, and progressive delivery features. It enhances Kubernetes' native deployment strategies by offering more control over application updates.

---

## Key Concepts

### Rollouts

- **Definition**: A Rollout is a Kubernetes resource that manages the deployment of applications using advanced strategies beyond standard rolling updates.
- **Strategies**:
  - **Blue-Green Deployment**: Maintains two environments (blue and green) and switches traffic between them to minimize downtime during updates.
  - **Canary Release**: Gradually shifts traffic to the new version while monitoring metrics to ensure stability.

---

## Installation

### Terraform-Based Installation

To install Argo Rollouts using Terraform, use the following configuration:

```hcl
resource "helm_release" "argo_rollouts" {
  name            = "argo-rollouts"
  repository      = "https://argoproj.github.io/argo-helm"
  chart           = "argo-rollouts"
  namespace       = kubernetes_namespace.argo_cd_local.metadata[0].name
  atomic          = true
  cleanup_on_fail = true
  values          = [file("${path.module}/values/argo-rollouts-values.yaml")]
}
```

**Explanation**:
- **Helm Release**: Installs the Argo Rollouts Helm chart.
- **Repository**: Points to the official Argo Helm chart repository.
- **Namespace**: Ensures the release is installed in the correct Kubernetes namespace, which should match your Argo CD namespace.
- **Values File**: Customize Argo Rollouts installation by specifying a `values.yaml` file with your configurations.

### Customize `values.yaml`

Ensure you have a file like `values/argo-rollouts-values.yaml` with your desired configurations for Argo Rollouts. For example:

```yaml
metrics:
  enabled: true
controller:
  replicas: 2
  logLevel: "info"
service:
  type: ClusterIP
```

Apply the Terraform configuration to install Argo Rollouts:

```bash
terraform apply
```

---

## Argo Rollouts CLI

To manage rollouts using the CLI, install the `kubectl-argo-rollouts` plugin:

```bash
# Download the latest version of the plugin
curl -LO https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-linux-amd64

# Make the binary executable
chmod +x ./kubectl-argo-rollouts-linux-amd64

# Move the binary to your PATH
mv ./kubectl-argo-rollouts-linux-amd64 /usr/local/bin/kubectl-argo-rollouts

# Test the installation
kubectl argo rollouts version
```

---

## Accessing the Argo Rollouts Dashboard

After installation, you can access the Argo Rollouts dashboard:

```bash
kubectl argo rollouts dashboard
```

This command starts a local server, and you can access the dashboard at `http://localhost:3100`.

---

## Basic Commands

### Rollout Management

**Get Rollout Status**  
```bash
kubectl argo rollouts get rollout <ROLLOUT_NAME>
```

**Watch Rollout Progress**  
```bash
kubectl argo rollouts get rollout <ROLLOUT_NAME> --watch
```

**Pause a Rollout**  
```bash
kubectl argo rollouts pause <ROLLOUT_NAME>
```

**Resume a Rollout**  
```bash
kubectl argo rollouts resume <ROLLOUT_NAME>
```

**Promote a Rollout**  
```bash
kubectl argo rollouts promote <ROLLOUT_NAME>
```

**Abort a Rollout**  
```bash
kubectl argo rollouts abort <ROLLOUT_NAME>
```

---

## Additional Resources

- [Argo Rollouts Documentation](https://argoproj.github.io/argo-rollouts/)
- [Argo Rollouts GitHub Repository](https://github.com/argoproj/argo-rollouts)
- [Argo Rollouts Examples](https://github.com/argoproj/argo-rollouts/tree/master/examples)
