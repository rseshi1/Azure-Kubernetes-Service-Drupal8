# CI/CD Pipeline

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

```mermaid
flowchart LR
    A[Commit / PR] --> B[Checkout]
    B --> Image[Build image]
    Image --> Deploy[Deploy / apply]
    Deploy --> Pages[Publish DeepWiki]
```
