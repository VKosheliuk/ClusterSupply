
# ClusterSupply Development Roadmap

## Overview

The project is planned as a six-month individual development effort. The roadmap is divided into six stages, each producing a concrete technical result.

The estimated development effort is 780 hours.

## Development Schedule

| Period | Work Package | Main Activities | Expected Deliverables | Hours |
|---|---|---|---|---:|
| Month 1 | Research and Design | Requirements analysis, standards review, architecture, data model, API design | Architecture specification and initial test cases | 100 |
| Month 2 | Metadata Ingestion | CycloneDX and SPDX parsers, validation, metadata extraction and normalization | Working ingestion module | 130 |
| Month 3 | Package Identity Resolution | MPIR implementation, attribute comparison, dependency analysis, matching classification | Initial MPIR engine and test results | 170 |
| Month 4 | Verification Engine | Sigstore and in-toto integration, signature and provenance status handling | Verification module | 130 |
| Month 5 | Kubernetes Integration | Admission webhook, REST API integration, configurable policies | Kubernetes integration prototype | 130 |
| Month 6 | Evaluation and Release | Functional and performance testing, documentation, benchmarking, public release | Prototype release and evaluation report | 120 |
| **Total** | | | | **780** |

## Milestones

### M1 — Architecture Specification
**Target:** End of Month 1

- Define the system architecture.
- Specify the metadata model.
- Document the API structure.
- Prepare initial test scenarios.

### M2 — Metadata Ingestion
**Target:** End of Month 2

- Implement CycloneDX and SPDX input support.
- Add document validation.
- Extract package identifiers and dependency information.

### M3 — MPIR Implementation
**Target:** End of Month 3

- Implement multi-stage package matching.
- Introduce Matched, Probable, Unresolved, and Conflict statuses.
- Prepare labelled test cases.

### M4 — Verification Integration
**Target:** End of Month 4

- Integrate Sigstore and in-toto tooling.
- Represent valid, invalid, missing, and unavailable verification states.
- Test incomplete verification scenarios.

### M5 — Kubernetes Integration
**Target:** End of Month 5

- Implement the admission webhook.
- Connect it to the ClusterSupply API.
- Test configurable deployment policies.

### M6 — Evaluation and Public Release
**Target:** End of Month 6

- Complete functional and performance tests.
- Document evaluation results.
- Publish the prototype and technical documentation.

## Completion Criteria

The project will be considered complete when:

- CycloneDX and SPDX metadata can be ingested and validated.
- The MPIR engine can classify package identity comparisons.
- Signature and provenance checks can be performed using existing tools.
- Verification results are accessible through the REST API.
- The Kubernetes integration demonstrates configurable admission decisions.
- Source code, documentation, and evaluation materials are publicly available.

## Project Scope

The initial implementation will focus on a working prototype and its evaluation. Development of alternative SBOM formats, cryptographic mechanisms, or a full commercial supply-chain security platform is outside the planned scope.
