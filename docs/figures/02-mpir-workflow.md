
# Figure 2. Multi-Stage Package Identity Resolution Workflow

The workflow illustrates how ClusterSupply compares package records and assigns an explicit identity-resolution status.

```mermaid
flowchart TD
    A["Input Package Records"] --> B["Extract Package Attributes"]
    B --> C["Normalize Metadata"]
    C --> D["Check Exact Identifiers"]

    D --> E{"Valid PURL or CPE Match?"}

    E -->|Yes| F["Verify Critical Attributes"]
    E -->|No| G["Compare Package Attributes"]

    G --> H["Compare Name, Version, Ecosystem, Namespace and Source"]
    H --> I["Analyze Dependency References"]

    F --> J["Check for Critical Contradictions"]
    I --> J

    J --> K{"Critical Contradiction?"}

    K -->|Yes| L["Conflict"]
    K -->|No| M["Calculate Matching Confidence"]

    M --> N{"Confidence Level"}

    N -->|">= 0.90"| O["Matched"]
    N -->|"0.70 to < 0.90"| P["Probable"]
    N -->|"< 0.70"| Q["Unresolved"]

    L --> R["Store Result and Evidence"]
    O --> R
    P --> R
    Q --> R

    R --> S["Expose Result through REST API"]
```

## Description

The MPIR mechanism uses several stages to establish whether package records refer to the same software component.

Exact identifiers are evaluated first. When they are unavailable, the process compares package attributes and dependency references.

Critical contradictions are handled explicitly. A high similarity score must not override a contradiction in an important identifier or package version.

The initial confidence thresholds are:

| Status | Initial threshold |
|---|---|
| Matched | Confidence >= 0.90 |
| Probable | 0.70 <= Confidence < 0.90 |
| Unresolved | Confidence < 0.70 |
| Conflict | Critical contradiction detected |

These thresholds are initial design parameters and will be calibrated during experimental evaluation.
