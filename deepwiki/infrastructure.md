# Infrastructure

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/Azure-Kubernetes-Service-Drupal8`](https://github.com/rseshi1/Azure-Kubernetes-Service-Drupal8)  
**Default branch:** `master`  
**Generated:** 2026-06-25 01:17 UTC

## Infrastructure-as-Code

_No Terraform detected._

## Kubernetes

- `manifests/sa-secrets.yml`
- `manifests/db-secrets.yml`
- `manifests/service.yml`
- `manifests/pv-pvc.yml`
- `manifests/deployment.yml`

## Containers

- `Dockerfile`

## Configuration files

- `.gitignore`
- `apache2.conf`

## Topology

```mermaid
graph TD
    Dev["Developer"] --> Repo["Git repository"]
    Repo --> Img["Container image"]
    Img --> K8s["Kubernetes cluster"]
```
