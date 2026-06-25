# Deployment

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/Azure-Kubernetes-Service-Drupal8`](https://github.com/rseshi1/Azure-Kubernetes-Service-Drupal8)  
**Default branch:** `master`  
**Generated:** 2026-06-25 01:17 UTC

## Deployment model

Workloads are deployed to **Kubernetes** by applying the manifests in this repository (`kubectl apply`).

```mermaid
graph TD
    Dev["Developer"] --> Repo["Git repository"]
    Repo --> Img["Container image"]
    Img --> K8s["Kubernetes cluster"]
```

## Build process

- `docker build` using `Dockerfile`.

## Deployment artifacts

| Type | Files |
| --- | --- |
| Dockerfiles | `Dockerfile` |
| Kubernetes manifests | `manifests/sa-secrets.yml`, `manifests/db-secrets.yml`, `manifests/service.yml`, `manifests/pv-pvc.yml`, `manifests/deployment.yml` |

## Promotion / environments

Environment promotion is inferred from CI/CD configuration. Review
[`.github/workflows`](https://github.com/rseshi1/Azure-Kubernetes-Service-Drupal8/tree/master/.github/workflows)
(none present) for the authoritative process.
