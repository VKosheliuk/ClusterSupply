
# ClusterSupply System Requirements

## 1. Purpose

This document defines the initial functional and non-functional requirements for ClusterSupply.

The requirements describe the expected behavior of the prototype and provide a basis for implementation and evaluation.

## 2. Functional Requirements

### FR-01. SBOM Ingestion

The system shall accept software metadata in CycloneDX and SPDX formats.

### FR-02. Document Validation

The system shall validate input documents and report structural or metadata-related errors.

### FR-03. Metadata Extraction

The system shall extract package names, versions, identifiers, ecosystems, namespaces, source references, and dependency relationships where available.

### FR-04. Metadata Normalization

The system shall normalize package attributes while preserving the original input values.

### FR-05. Package Identity Resolution

The system shall compare package records using exact identifiers, package attributes, and dependency information.

### FR-06. Matching Classification

The system shall assign one of four identity-resolution statuses:

- Matched
- Probable
- Unresolved
- Conflict

### FR-07. Contradiction Handling

The system shall identify critical contradictions in package identifiers and attributes and shall not allow similarity scores to override such contradictions.

### FR-08. Signature Verification

The system shall support signature verification through existing Sigstore tooling.

### FR-09. Provenance Verification

The system shall support provenance verification using existing in-toto tooling.

### FR-10. Verification Status Management

The system shall distinguish the following verification outcomes:

- Valid
- Invalid
- Missing
- Unavailable

### FR-11. Data Persistence

The system shall store package records, source references, dependencies, identity-resolution results, and verification statuses.

### FR-12. REST API

The system shall expose package assessment information through a documented REST API.

### FR-13. Kubernetes Integration

The system shall provide an admission webhook capable of obtaining package assessment information and applying configurable deployment policies.

### FR-14. Failure Handling

The system shall explicitly report incomplete or unavailable verification information rather than treating it as successful verification.

## 3. Non-Functional Requirements

### NFR-01. Modularity

The implementation shall separate ingestion, normalization, identity resolution, verification, storage, and API functionality into distinct modules.

### NFR-02. Interoperability

The system shall use established SBOM formats and package identification conventions.

### NFR-03. Traceability

The system shall preserve references to the source metadata used during package comparison and verification.

### NFR-04. Reliability

Processing errors and unavailable external verification services shall be represented explicitly.

### NFR-05. Extensibility

The architecture shall allow additional metadata sources and verification tools to be integrated later.

### NFR-06. Documentation

The project shall provide installation instructions, API documentation, configuration examples, and test scenarios.

## 4. Initial Technical Constraints

| Area | Initial Constraint |
|---|---|
| Implementation language | Python |
| API framework | FastAPI |
| Database | PostgreSQL |
| Input formats | CycloneDX and SPDX |
| Package identifiers | PURL and CPE |
| Signature verification | Sigstore |
| Provenance verification | in-toto |
| Deployment integration | Kubernetes |

## 5. Requirement Validation

Each functional requirement will be linked to at least one test scenario.

The requirements will be reviewed during implementation and may be refined where interoperability or testing reveals additional constraints.
