## What is Argo Workflows?

Argo Workflows is an open-source, container-native workflow engine for orchestrating parallel jobs on Kubernetes. It allows users to define workflows where each step is a container, enabling the modeling of multi-step processes as a sequence of tasks or as a directed acyclic graph (DAG) of dependencies.

---

## Key Concepts

### Workflows

- **Definition**: A Workflow is a Kubernetes Custom Resource Definition (CRD) that defines a sequence of tasks to be executed. Each task runs in its own container, and tasks can be organized sequentially or in parallel.
- **Components**:
  - **Templates**: Reusable definitions of tasks or steps within a workflow.
  - **Steps**: Individual tasks defined within a template, executed sequentially or in parallel.
  - **DAG (Directed Acyclic Graph)**: A method to define the execution order of tasks based on their dependencies.

---

### Features

- **Container-Native**: Designed specifically for Kubernetes, leveraging its native features.
- **Scalability**: Capable of managing complex workflows with numerous steps and dependencies.
- **Flexibility**: Supports loops, conditionals, and parameterization within workflows.
- **Visualization**: Provides a web UI to visualize and manage workflows.

---

## Installation

### Terraform-Based Installation

To install Argo Workflows using Terraform, use the following configuration:

```hcl
resource "helm_release" "argo_workflows" {
  name       = "argo-workflows"
  repository = "https://argoproj.github.io/argo-helm"
  chart      = "argo-workflows"
  namespace  = "argo"

  # Optional: Specify the chart version
  # version = "0.18.0"

  # Optional: Provide custom values
  values = [file("${path.module}/values/argo-workflows-values.yaml")]

  # Optional: Additional settings
  atomic          = true
  cleanup_on_fail = true
}
```

### Explanation

- **name**: The release name for the Helm chart.
- **repository**: The URL of the Argo Helm chart repository.
- **chart**: The name of the chart to install.
- **namespace**: The Kubernetes namespace where Argo Workflows will be deployed. Ensure this namespace exists or create it using Terraform's `kubernetes_namespace` resource.
- **version** (optional): The specific version of the chart to install. If omitted, the latest version is used.
- **values** (optional): Path to a YAML file containing custom configuration values for the chart.
- **atomic** (optional): If set to `true`, the installation process will roll back changes in case of a failure.
- **cleanup_on_fail** (optional): If set to `true`, failed releases are cleaned up automatically.

---

## Argo CLI

Argo Workflows includes a command-line interface (CLI) tool, `argo`, for managing workflows. The CLI can be installed as follows:

```bash
# Download the latest version
curl -sLO https://github.com/argoproj/argo-workflows/releases/latest/download/argo-linux-amd64.gz

# Unzip
gunzip argo-linux-amd64.gz

# Make binary executable
chmod +x argo-linux-amd64

# Move binary to path
mv ./argo-linux-amd64 /usr/local/bin/argo

# Test installation
argo version
```

Replace `argo-linux-amd64` with the appropriate binary for your operating system.

---

## Basic Commands

**Submit a Workflow**

```bash
argo submit -n argo --watch https://raw.githubusercontent.com/argoproj/argo-workflows/master/examples/hello-world.yaml
```

This command submits a workflow and watches its progress.

**List Workflows**

```bash
argo list -n argo
```

Displays a list of workflows in the `argo` namespace.

**Get Workflow Details**

```bash
argo get -n argo <WORKFLOW_NAME>
```

Retrieves detailed information about a specific workflow.

**View Workflow Logs**

```bash
argo logs -n argo <WORKFLOW_NAME>
```

Shows the logs of a workflow's pods.

**Delete a Workflow**

```bash
argo delete -n argo <WORKFLOW_NAME>
```

Removes a workflow and its associated resources.

---

## Additional Resources

- [Argo Workflows Documentation](https://argo-workflows.readthedocs.io/en/latest/)
- [Argo Workflows GitHub Repository](https://github.com/argoproj/argo-workflows)
- [Argo Workflows Examples](https://github.com/argoproj/argo-workflows/tree/master/examples)
