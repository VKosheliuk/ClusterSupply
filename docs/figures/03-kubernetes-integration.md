
# Figure 3. Kubernetes Admission Control Integration

## Purpose

This figure illustrates how ClusterSupply integrates with the Kubernetes
admission control mechanism to evaluate software supply-chain metadata
before a workload is admitted to the cluster.

The integration uses a Kubernetes admission webhook and the ClusterSupply
REST API. Package identity resolution and provenance verification are
performed as separate operations. Their results are combined by the
admission policy engine.

## Sequence diagram

```mermaid
sequenceDiagram
    autonumber

    participant CI as Developer / CI Pipeline
    participant K8S as Kubernetes API Server
    participant WH as ClusterSupply Admission Webhook
    participant API as ClusterSupply REST API
    participant MPIR as Package Identity Resolution
    participant VER as Signature & Provenance Verification
    participant DB as PostgreSQL
    participant POL as Admission Policy Engine

    CI->>K8S: Submit workload manifest
    K8S->>WH: AdmissionReview request

    WH->>WH: Validate request structure
    WH->>API: Request package assessment

    API->>MPIR: Resolve package identities
    MPIR->>DB: Retrieve metadata and identity records
    DB-->>MPIR: Existing package records

    MPIR->>MPIR: Normalize and compare identifiers
    MPIR->>MPIR: Evaluate matching evidence
    MPIR-->>API: Identity status and confidence

    API->>VER: Verify available signatures and provenance
    VER->>DB: Retrieve verification evidence
    DB-->>VER: Signature and provenance references

    VER->>VER: Validate available evidence
    VER-->>API: Verification status

    API-->>WH: Package assessment results

    WH->>POL: Evaluate identity and verification results
    POL->>POL: Apply configured admission policy

    alt Policy requirements satisfied
        POL-->>WH: Allow
        WH-->>K8S: AdmissionResponse: allowed
        K8S-->>CI: Workload accepted
    else Policy requirements not satisfied
        POL-->>WH: Deny with reason
        WH-->>K8S: AdmissionResponse: denied
        K8S-->>CI: Workload rejected
    else Verification unavailable or incomplete
        POL->>POL: Apply unavailable-data policy
        POL-->>WH: Allow or deny according to configuration
        WH-->>K8S: AdmissionResponse with decision
        K8S-->>CI: Admission result
    end
```

## Processing logic

1. **Workload submission.** A developer or CI pipeline submits a Kubernetes
   workload manifest to the Kubernetes API server.

2. **Admission interception.** The API server sends an AdmissionReview
   request to the ClusterSupply webhook.

3. **Package assessment.** The webhook requests an assessment through
   the ClusterSupply REST API.

4. **Identity resolution.** MPIR normalizes package identifiers and
   evaluates matching evidence. It returns one of four statuses:
   `Matched`, `Probable`, `Unresolved`, or `Conflict`.

5. **Evidence verification.** The verification component checks available
   signature and provenance evidence using the supported Sigstore and
   in-toto integrations. Identity resolution does not itself establish
   package authenticity.

6. **Policy evaluation.** The admission policy engine evaluates the
   identity and verification results against administrator-defined rules.

7. **Admission decision.** The webhook returns an allow or deny response.
   Incomplete or unavailable verification data is handled according to
   an explicitly configured policy and is never silently treated as
   successful verification.

## Architectural constraints

- The webhook acts as an integration point, not as the implementation
  of the package identity algorithm.
- MPIR and provenance verification remain logically independent.
- Admission decisions must include an explanatory status or reason.
- Verification failures and unavailable services must be distinguishable
  from valid verification results.
- The policy for incomplete or unavailable evidence must be configurable.
- The webhook should enforce a bounded request timeout and handle
  upstream service errors without returning misleading results.
- The integration should support reproducible tests using workloads with
  valid, invalid, incomplete, and conflicting package metadata.

## Expected output

The integration provides a policy decision for each assessed workload:

| Assessment condition | Example policy outcome |
|---|---|
| Identity matched; evidence valid | Allow |
| Identity conflict detected | Deny |
| Identity unresolved | Apply configured policy |
| Signature or provenance invalid | Deny |
| Verification evidence unavailable | Apply configured policy |
| Required metadata missing | Apply configured policy |

The table describes example policy settings rather than mandatory
decisions imposed by ClusterSupply.
