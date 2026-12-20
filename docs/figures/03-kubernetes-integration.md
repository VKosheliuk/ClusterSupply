
# Figure 3. Kubernetes Admission Control Integration

The sequence diagram presents the interaction between a workload submission, the Kubernetes API server, the ClusterSupply API, and the configured deployment policy.

```mermaid
sequenceDiagram
    autonumber
    participant U as Developer / CI Pipeline
    participant K as Kubernetes API Server
    participant W as Admission Webhook
    participant A as ClusterSupply REST API
    participant V as Verification Engine
    participant DB as PostgreSQL
    participant P as Deployment Policy

    U->>K: Submit workload deployment
    K->>W: AdmissionReview request
    W->>A: Request package verification results
    A->>DB: Retrieve identity and verification data
    DB-->>A: Return stored metadata and status
    A->>V: Verify missing or outdated evidence
    V-->>A: Return verification status
    A-->>W: Return package assessment
    W->>P: Evaluate configured deployment policy
    P-->>W: Allow / Deny / Handle as Incomplete
    W-->>K: AdmissionReview response

    alt Deployment permitted
        K-->>U: Workload accepted
    else Deployment rejected
        K-->>U: Workload rejected with reason
    else Verification unavailable
        K-->>U: Apply configured unavailable-result policy
    end
```

## Description

The Kubernetes admission webhook obtains package identity and verification results through the ClusterSupply REST API.

The configured deployment policy determines how the cluster handles verified, invalid, incomplete, or unavailable results.

An unavailable verification service must not be interpreted as a successful verification. The operator can configure the required behavior for such cases, including whether deployment is permitted or rejected.
