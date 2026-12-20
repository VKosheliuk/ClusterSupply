# ClusterSupply

**An open-source toolkit for software supply-chain metadata correlation and verification.**

## Overview

ClusterSupply aims to improve the correlation of software package metadata collected from different supply-chain sources.

SBOM documents, package repositories, vulnerability databases, and build systems may describe the same software component using different identifiers and version conventions. This can make it difficult to associate relevant security information with the correct package.

The project proposes a Multi-Stage Package Identity Resolution (MPIR) mechanism to compare package records, identify inconsistencies, and preserve uncertain or conflicting results.

ClusterSupply also plans to integrate existing signature and provenance verification tools and provide a Kubernetes admission-control integration.

## Main objectives

- Ingest CycloneDX and SPDX SBOM documents.
- Normalize package metadata and identifiers.
- Correlate package records using the MPIR mechanism.
- Identify matched, probable, unresolved, and conflicting records.
- Support signature and provenance verification using existing tools.
- Provide verification results through a REST API.
- Demonstrate integration with Kubernetes admission control.

## Documentation

- [Problem Statement](docs/problem-statement.md)
- [Technical Architecture](docs/technical-architecture.md)
- [System Architecture Diagram](docs/figures/01-system-architecture.md)
- [MPIR Workflow Diagram](docs/figures/02-mpir-workflow.md)
- [Kubernetes Integration Diagram](docs/figures/03-kubernetes-integration.md)

## Planned Technology Stack

- Python
- FastAPI
- PostgreSQL
- CycloneDX and SPDX
- Package URL (PURL)
- Sigstore
- in-toto
- Kubernetes

## Project Status

The project is in the design and development planning stage.
Implementation, testing, and evaluation results will be documented as they become available.

## License

The licensing terms will be specified in the LICENSE file.
