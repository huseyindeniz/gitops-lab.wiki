## What is GKE?

Google Kubernetes Engine (GKE) is a managed Kubernetes service provided by Google Cloud. It simplifies the deployment, management, and scaling of Kubernetes clusters in the cloud.

In this setup, **GKE clusters are created and managed using Terraform**, with the `gcloud` CLI tool used for authentication and integration with the Google Cloud platform.

---

## Key Points About the `gcloud` CLI Tool

- **Purpose**: The `gcloud` CLI is the command-line interface for managing Google Cloud resources.
- **Use Case**:
  - Authenticate with Google Cloud to provide Terraform with the necessary permissions for creating and managing GKE clusters.
  - Retrieve GKE cluster credentials and configure the local `kubectl` context for interaction with the Kubernetes API.

---

## Configuring `kubectl` Context for GKE

To set up `kubectl` to interact with a GKE cluster, use the following commands:

```bash
gcloud init
gcloud auth application-default login
gcloud container clusters list
gcloud components install gke-gcloud-auth-plugin
gcloud container clusters get-credentials $(terraform output -raw kubernetes_cluster_name) --region $(terraform output -raw region)
```

- **Explanation**:
  - `gcloud init`: Configures the `gcloud` CLI for your Google Cloud account and sets the default project and region.
  - `gcloud auth application-default login`: Logs in to Google Cloud for application default credentials, required for Terraform and other CLI operations.
  - `gcloud container clusters list`: Lists all available GKE clusters in your Google Cloud account.
  - `gcloud components install gke-gcloud-auth-plugin`: Installs the GKE authentication plugin for Kubernetes.
  - `gcloud container clusters get-credentials`: Fetches credentials for the GKE cluster and updates the kubeconfig file with the correct context.

---

## Terraform Files

The Terraform configuration for creating and managing GKE clusters can be found in the following location within this repository:

```bash
/terraform/gke
```

---

## Additional Resources

- [Google Cloud CLI Documentation](https://cloud.google.com/sdk/docs)
- [GKE Documentation](https://cloud.google.com/kubernetes-engine/docs)
- [Terraform GCP Provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
