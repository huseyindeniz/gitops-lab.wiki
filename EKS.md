## What is EKS?

Amazon Elastic Kubernetes Service (EKS) is a managed Kubernetes service provided by AWS. It simplifies the deployment, management, and scaling of Kubernetes clusters in the cloud.

In this setup, **EKS clusters are created and managed using Terraform**, with the `aws` CLI tool used for authentication and integration with the AWS cloud platform.

---

## Key Points About the `aws` CLI Tool

- **Purpose**: The `aws` CLI is the command-line interface for managing AWS resources.
- **Use Case**:
  - Authenticate with AWS to provide Terraform with the necessary permissions for creating and managing EKS clusters.
  - Retrieve EKS cluster credentials and configure the local `kubectl` context for interaction with the Kubernetes API.

---

## Configuring `kubectl` Context for EKS

To set up `kubectl` to interact with an EKS cluster, use the following commands:

```bash
aws configure
aws eks list-clusters
aws eks --region $(terraform output -raw region) update-kubeconfig --name $(terraform output -raw cluster_name)
```

- **Explanation**:
  - `aws configure`: Sets up your AWS credentials and default region. This is required for Terraform and `aws` CLI commands to work correctly.
  - `aws eks list-clusters`: Lists all available EKS clusters in your AWS account.
  - `aws eks update-kubeconfig`: Fetches credentials for the EKS cluster and updates the kubeconfig file with the correct context.

---

## Terraform Files

The Terraform configuration for creating and managing EKS clusters can be found in the following location within this repository:

```bash
/terraform/aws
```

---

## Additional Resources

- [AWS CLI Documentation](https://aws.amazon.com/cli/)
- [AWS EKS Documentation](https://docs.aws.amazon.com/eks/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
