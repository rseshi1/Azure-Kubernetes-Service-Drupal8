# Architecture Diagram

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

```mermaid
graph TD
    U["Consumer / User"]
    C0["manifests<br/>(5 files)"]
    U --> C0
    C1["docroot<br/>(1 files)"]
    U --> C1
    RT["Runtime: Containers/Kubernetes"]
    C0 --> RT
    C1 --> RT
```
