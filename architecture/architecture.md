
# Project Architecture

```mermaid
flowchart TD
    A[Developer / GitHub]

    subgraph AWS["AWS EC2 - Ubuntu"]
        B[Jenkins - Port 8081]
        C[HashiCorp Vault - Port 8200]
        D[AppRole Authentication]
        E[Least Privilege Policy]
        F[KV v2 - secret/jenkins]
        G[KV v2 - secret/admin]

        B -->|Authenticate| D
        D --> C
        C --> E
        E -->|Access Granted| F
        E -.->|Access Denied| G
        F -->|Inject Secrets| B
    end

    A -.->|Project Source Code| B

    style B fill:#F5B7B1,color:#000
    style C fill:#F9E79F,color:#000
    style F fill:#ABEBC6,color:#000
    style G fill:#F1948A,color:#000
```

## Architecture Overview

- Jenkins and HashiCorp Vault run on an AWS EC2 instance.
- Jenkins authenticates to Vault using AppRole.
- Vault policies enforce least-privilege access.
- Authorized secrets are injected into the Jenkins pipeline.
- Unauthorized admin secrets are blocked.
- Secret rotation is supported using KV v2 versioning.
- Secret values are not exposed in Jenkins console logs.

This is a single-instance learning environment.
