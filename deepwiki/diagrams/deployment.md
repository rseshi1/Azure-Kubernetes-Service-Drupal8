# Deployment Topology

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

```mermaid
graph TD
    Dev["Developer"] --> Repo["Git repository"]
    Repo --> Img["Container image"]
    Img --> K8s["Kubernetes cluster"]
```
