# ClusterSupply_1

**An open-source toolkit for software supply-chain metadata correlation and verification.**

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![CycloneDX](https://img.shields.io/badge/CycloneDX-SBOM-5B2C91)](https://cyclonedx.org/)
[![SPDX](https://img.shields.io/badge/SPDX-SBOM-005A9C)](https://spdx.dev/)
[![PURL](https://img.shields.io/badge/PURL-Package%20Identifier-6A737D)](https://github.com/package-url/purl-spec)
[![Sigstore](https://img.shields.io/badge/Sigstore-Signature%20Verification-2F6F9F)](https://www.sigstore.dev/)
[![in-toto](https://img.shields.io/badge/in--toto-Provenance-4B6F44)](https://in-toto.io/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Admission%20Control-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

## Overview

Software components are described across multiple supply-chain sources, including Software Bill of Materials (SBOM) documents, package repositories, vulnerability databases, and build systems. However, these sources may use different identifiers, naming conventions, namespaces, and version formats for the same package.

As a result, establishing whether records refer to the same software component can be difficult. Incorrect associations may lead to misleading vulnerability information or unreliable links between packages and their provenance records.

ClusterSupply addresses this problem through a **Multi-Stage Package Identity Resolution (MPIR)** mechanism. It evaluates package identifiers and metadata attributes, compares available evidence, and classifies relationships between package records as `Matched`, `Probable`, `Unresolved`, or `Conflict`.

Package identity resolution is treated separately from signature and provenance verification: identifying two records as referring to the same component does not, by itself, establish the authenticity or integrity of that component.

The project also aims to integrate existing signature and provenance verification tools and demonstrate how their results can be used in Kubernetes admission-control workflows.

## Key Objectives

- **SBOM ingestion:** Support CycloneDX and SPDX documents.
- **Metadata normalization:** Standardize package names, versions, namespaces, ecosystems, and identifiers.
- **Package identity resolution:** Develop and implement the MPIR mechanism for correlating package records.
- **Conflict detection:** Identify inconsistent identifiers and contradictory package attributes.
- **Evidence preservation:** Retain matching evidence and represent uncertain or unresolved results explicitly.
- **Signature verification:** Integrate established software artifact signature verification tools.
- **Provenance verification:** Support provenance assessment using existing standards and tools.
- **REST API:** Expose package identity and verification results through documented API endpoints.
- **Kubernetes integration:** Demonstrate the use of assessment results in admission-control policies.

## Architecture Overview

ClusterSupply is planned as a modular application with the following logical components:

1. **SBOM Ingestion Layer** – receives, parses, and validates CycloneDX and SPDX documents.
2. **Metadata Normalization Layer** – extracts and standardizes package identifiers and attributes.
3. **MPIR Engine** – compares package records, evaluates matching evidence, and determines identity-resolution statuses.
4. **Verification Layer** – integrates signature and provenance verification mechanisms.
5. **Storage and API Layer** – persists metadata and exposes assessment results through a REST API.
6. **Kubernetes Integration Layer** – connects the assessment API to Kubernetes admission-control workflows.

The initial implementation is planned around a modular architecture rather than a distributed microservices deployment. This keeps the prototype manageable while preserving separation between its main functional components.

Detailed component descriptions and data flows are provided in the technical documentation.

## Package Identity Resolution

MPIR is the central technical component of ClusterSupply.

The planned resolution process includes:

1. Extraction of package identifiers and metadata attributes.
2. Normalization of package names, versions, namespaces, and ecosystems.
3. Exact identifier comparison, including PURL and CPE where available.
4. Attribute-based comparison when exact identifiers are missing or insufficient.
5. Evaluation of dependency references and other available contextual evidence.
6. Detection of contradictions in identity-defining attributes.
7. Assignment of a resolution status with supporting evidence.

The mechanism distinguishes between:

| Status | Meaning |
|---|---|
| `Matched` | Available evidence supports a package identity match. |
| `Probable` | Evidence suggests a match, but does not meet the required confidence threshold. |
| `Unresolved` | Available information is insufficient to establish package identity. |
| `Conflict` | Contradictory identity-defining attributes prevent a reliable match. |

The matching thresholds and decision criteria will be calibrated and evaluated using test datasets. A resolution result is not equivalent to a trust or authenticity assessment.

See [MPIR Specification](docs/mpir-specification.md) for the planned methodology.

## Documentation

The repository documentation describes the problem, proposed architecture, implementation requirements, development stages, and evaluation methodology.

| Document | Description |
|---|---|
| [Problem Statement](docs/problem-statement.md) | Background, problem definition, and project scope |
| [Technical Architecture](docs/technical-architecture.md) | Components, interfaces, and system data flows |
| [Development Roadmap](docs/roadmap.md) | Six-month development plan and milestones |
| [System Requirements](docs/requirements.md) | Functional and non-functional requirements |
| [MPIR Specification](docs/mpir-specification.md) | Package identity resolution methodology |
| [Evaluation Plan](docs/evaluation-plan.md) | Test scenarios, metrics, and acceptance targets |

### Architecture Diagrams

- [Figure 1 – Overall System Architecture](docs/figures/01-system-architecture.md)
- [Figure 2 – MPIR Workflow](docs/figures/02-mpir-workflow.md)
- [Figure 3 – Kubernetes Admission Control Integration](docs/figures/03-kubernetes-integration.md)

## Planned Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| API Framework | FastAPI |
| Database | PostgreSQL |
| SBOM Formats | CycloneDX, SPDX |
| Package Identification | Package URL (PURL), CPE |
| Signature Verification | Sigstore |
| Provenance Verification | in-toto |
| Orchestration and Integration | Kubernetes |

The implementation will reuse existing standards, libraries, and verification tools wherever practical. The technology choices may be refined during development to maintain compatibility with the relevant upstream projects.

The badges above identify the planned technology stack; they do not indicate that all integrations have already been implemented.

## Evaluation Approach

The prototype will be evaluated using datasets containing package records with different identifiers, naming conventions, version formats, and levels of metadata completeness.

The planned evaluation will consider:

- Metadata coverage.
- Package matching precision, recall, and F1-score.
- Detection of conflicting and unresolved records.
- Dependency traceability.
- Processing time and resource consumption.
- Kubernetes admission-control response time and failure handling.

Quantitative acceptance targets and test scenarios are described in the [Evaluation Plan](docs/evaluation-plan.md). They represent planned evaluation criteria, not measured results.

## Project Status

**Current stage: Design and Development Planning**

ClusterSupply is currently in the design and planning stage. The architecture, MPIR methodology, system requirements, and evaluation approach are being defined.

Implementation, functional testing, performance benchmarking, and evaluation results will be added to the repository as they become available.

## Planned Development Activities

- [ ] Define and document MPIR matching stages and resolution criteria.
- [ ] Implement CycloneDX and SPDX ingestion.
- [ ] Develop metadata normalization.
- [ ] Implement the MPIR engine.
- [ ] Integrate signature verification.
- [ ] Integrate provenance verification.
- [ ] Develop the REST API and PostgreSQL persistence.
- [ ] Implement Kubernetes admission-control integration.
- [ ] Conduct functional and performance evaluation.
- [ ] Publish technical documentation and reproducible test scenarios.

The development sequence and milestones are maintained in the [Roadmap](docs/roadmap.md).

## Contributing

Technical feedback, issue reports, and suggestions related to package metadata interoperability, identity resolution, and supply-chain verification are welcome.

Contribution instructions, development setup, and testing procedures will be documented as the implementation progresses.

## Project

ClusterSupply is developed within the CodeSupply initiative,
contributing to the Open Internet Stack through open-source
software supply-chain security tooling.

## License

This project is licensed under the [Apache License, Version 2.0](LICENSE).

---

**ClusterSupply** — improving software supply-chain metadata correlation through package identity resolution and verification.
