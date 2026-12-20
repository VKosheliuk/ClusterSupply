
# Technical Architecture

## 1. Architecture Overview

ClusterSupply is designed as a modular application for correlating and verifying software supply-chain metadata. Its initial implementation will use a single deployable application with clearly separated internal modules.

The architecture is intended to support several metadata sources without depending on a particular package repository or commercial security platform.

## 2. Main Components

### 2.1. Metadata Ingestion Layer

The ingestion layer accepts software metadata from CycloneDX and SPDX documents and extracts package identifiers, names, versions, ecosystems, source references, and dependency relationships.

Input documents are validated before processing. Original metadata is retained so that normalization does not remove information that may be relevant during subsequent analysis.

### 2.2. Metadata Normalization and Identity Resolution

This component prepares package attributes for comparison and executes the proposed Multi-Stage Package Identity Resolution (MPIR) process.

The matching process considers exact identifiers where available, package attributes, and dependency information. Critical contradictions are handled separately from similarity scoring.

Each comparison produces one of four outcomes:

- Matched
- Probable
- Unresolved
- Conflict

The initial confidence thresholds are intended for evaluation and calibration rather than being treated as validated performance results.

### 2.3. Signature and Provenance Verification

The verification engine uses existing tools and specifications, including Sigstore and in-toto, to check available signature and provenance evidence.

Verification outcomes are represented separately from package identity results:

- Valid
- Invalid
- Missing
- Unavailable

This distinction prevents a successful identity match from being interpreted as proof of authenticity.

### 2.4. Data Storage and REST API

PostgreSQL stores package records, source references, dependency relationships, identity-resolution results, and verification statuses.

A FastAPI-based REST API provides access to the stored information and processing results.

### 2.5. Kubernetes Integration

A Kubernetes admission webhook requests package assessment information from the ClusterSupply API and applies configurable deployment policies.

The integration must distinguish verified, invalid, incomplete, and unavailable results. The response to unavailable verification services will be determined by the configured cluster policy.

## 3. Processing Workflow

The expected processing sequence is:

1. Receive SBOM or other package metadata.
2. Parse and validate the input.
3. Normalize package attributes.
4. Execute MPIR identity resolution.
5. Evaluate available signature and provenance evidence.
6. Store the results.
7. Expose the assessment through the REST API.
8. Provide the results to the Kubernetes admission workflow when required.

## 4. Technology Stack

| Component | Planned technology |
|---|---|
| Implementation language | Python |
| REST API | FastAPI |
| Database | PostgreSQL |
| SBOM formats | CycloneDX, SPDX |
| Package identification | PURL, CPE |
| Signature verification | Sigstore |
| Provenance verification | in-toto |
| Deployment integration | Kubernetes |

## 5. Architecture Diagrams

The following diagrams provide separate views of the proposed system.

### 5.1. Overall System Architecture

[Open the system architecture diagram](figures/01-system-architecture.md)

### 5.2. MPIR Workflow

[Open the MPIR workflow diagram](figures/02-mpir-workflow.md)

### 5.3. Kubernetes Integration

[Open the Kubernetes integration diagram](figures/03-kubernetes-integration.md)

## 6. Implementation Scope

The initial implementation focuses on metadata ingestion, package identity resolution, signature and provenance verification, and a Kubernetes admission-control demonstration.

The project will use established data formats and verification tools instead of introducing alternative SBOM formats or cryptographic mechanisms.