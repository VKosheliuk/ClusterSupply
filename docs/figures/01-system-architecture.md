
# Figure 1. Overall Architecture of ClusterSupply

The diagram presents the main components of ClusterSupply and the flow of metadata from external supply-chain sources to the verification and Kubernetes integration layers.

```mermaid
flowchart TB
    subgraph Sources["Software Supply Chain Data Sources"]
        A["CycloneDX SBOM"]
        B["SPDX Documents"]
        C["Package Repositories"]
        D["Vulnerability Databases"]
        E["Build and Provenance Records"]
    end

    subgraph Core["ClusterSupply Core"]
        F["Metadata Ingestion Layer"]
        G["Document Parsing and Validation"]
        H["Metadata Normalization"]
        I["Multi-Stage Package Identity Resolution (MPIR)"]
        J["Signature and Provenance Verification"]
    end

    subgraph Results["Processing Results"]
        K["Identity Status: Matched / Probable / Unresolved / Conflict"]
        L["Verification Status: Valid / Invalid / Missing / Unavailable"]
    end

    subgraph Platform["Data and Integration Layer"]
        M[("PostgreSQL Database")]
        N["FastAPI REST API"]
        O["Kubernetes Admission Webhook"]
        P["Configurable Deployment Policies"]
    end

    A --> F
    B --> F
    C --> F
    D --> F
    E --> F

    F --> G --> H --> I
    I --> K
    I --> J
    J --> L

    K --> M
    L --> M
    M <--> N
    N <--> O
    O --> P
```

## Description

ClusterSupply receives SBOM documents, package information, vulnerability records, and provenance metadata from different sources.

The ingestion layer validates incoming documents and extracts package attributes. The MPIR component correlates package records, while the verification engine evaluates available signature and provenance evidence.

The resulting identity and verification statuses are stored in PostgreSQL and made available through the REST API. The Kubernetes admission webhook can use these results when applying deployment policies.
