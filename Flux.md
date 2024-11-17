## What is Flux?

Flux is a set of continuous delivery tools for Kubernetes that enables GitOps workflows by automating the deployment of resources and updates to Kubernetes clusters. In this setup, **Flux is used exclusively for automatic image updates**.

---

## Key Points

- **Image Updates and Git Integration**:
  - Flux monitors container registries for new image tags.
  - When a new image tag is detected, Flux updates the relevant Kubernetes manifests and commits these changes back to the Git repository.

---

## Known Issues

### Windows Drive Limitation

The `bootstrap_git` resource in Flux does not work on Windows if Terraform is executed from a drive other than the `C:` drive.

- **Details**: See [Flux GitHub Issue #1153](https://github.com/fluxcd/flux2/issues/1153).
- **Workaround**: Clone the repository to the `C:` drive and work from there.

---

## Additional Resources

- [Flux Documentation](https://fluxcd.io/)
- [Flux GitHub Repository](https://github.com/fluxcd/flux2)
