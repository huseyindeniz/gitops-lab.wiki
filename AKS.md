## What is AKS?

Azure Kubernetes Service (AKS) is a managed Kubernetes service provided by Microsoft Azure. It simplifies the deployment, management, and operations of Kubernetes clusters.

In this setup, **AKS clusters are created and managed using Terraform**, with the `az` CLI tool used for authentication and integration with the Azure cloud platform.

---

## Key Points About the `az` CLI Tool

- **Purpose**: The `az` CLI is the command-line interface for managing Azure resources.
- **Use Case**:
  - Authenticate with Azure to provide Terraform with the necessary permissions for creating and managing AKS clusters.
  - Retrieve AKS cluster credentials and configure the local `kubectl` context for interaction with the Kubernetes API.

---

## Configuring `kubectl` Context for AKS

```bash
az login --allow-no-subscriptions
az sp create-for-rbac -n <name> --skip-assignment
az aks list
az aks get-credentials --resource-group $(terraform output -raw resource_group_name) --name $(terraform output -raw kubernetes_cluster_name)
```

- **Explanation**:
  - `az login --allow-no-subscriptions`: Authenticates the user with Azure, even if they have no active subscriptions.
  - `az sp create-for-rbac -n <name> --skip-assignment`: Creates a service principal, allowing Terraform to manage Azure resources.
  - `az aks list`: Lists all available AKS clusters in your Azure account.
  - `az aks get-credentials`: Fetches credentials for the AKS cluster and updates the kubeconfig file with the correct context.

---

## Terraform Files

The Terraform configuration for creating and managing AKS clusters can be found in the following location within this repository:

```bash
/terraform/azure
```

---

## Additional Resources

- [Azure CLI Documentation](https://learn.microsoft.com/en-us/cli/azure/)
- [Azure CLI AKS Commands](https://learn.microsoft.com/en-us/cli/azure/aks)
- [Terraform Azure Provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
