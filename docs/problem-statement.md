
# Problem Statement

## Background

Software supply-chain security increasingly depends on information collected at different stages of software development and distribution. Software Bills of Materials (SBOMs), package repositories, vulnerability databases, build records, and provenance attestations provide information that can help determine which components are included in a software product and whether their origin and integrity can be verified.

However, these sources do not always describe software packages consistently. The same component may be identified by a Package URL (PURL), a Common Platform Enumeration (CPE), repository-specific coordinates, or a combination of its name and version. Some records contain incomplete identifiers, different version conventions, or missing dependency references.

As a result, records referring to the same software component may remain disconnected.

## Problem Description

This inconsistency becomes particularly important when security information is correlated automatically. A vulnerability record may be associated with an SBOM component based on a similar package name, even though the records refer to different versions or ecosystems. Conversely, records describing the same package may fail to match because their identifiers are represented differently.

Both situations can affect the reliability of subsequent security assessments.

Existing standards and tools address individual parts of this process. CycloneDX and SPDX describe software components and dependencies, while Sigstore and in-toto provide mechanisms for signature and provenance verification. Combining information from these sources still requires careful handling of package identity, incomplete metadata, and conflicting records.

## Proposed Approach

ClusterSupply will investigate a method for correlating package records from different supply-chain sources while distinguishing confirmed matches from probable, unresolved, and conflicting cases.

The proposed Multi-Stage Package Identity Resolution (MPIR) mechanism will consider:

- Package identifiers, including PURL and CPE where available.
- Package names, versions, namespaces, and ecosystems.
- Repository and source information.
- Dependency relationships.
- Contradictions between critical package attributes.

Package identity resolution will remain separate from signature and provenance verification. Establishing that two records describe the same component does not, by itself, establish that the component is authentic or trustworthy.

## Practical Objective

The project will make identity-resolution and verification results available to software deployment workflows.

A Kubernetes integration will demonstrate how package metadata and verification status can be considered before a workload is admitted to a cluster. Incomplete or unavailable verification information will be represented explicitly rather than treated as successful verification.

## Expected Outcome

The expected outcome is an open-source prototype, accompanied by documented APIs, test scenarios, evaluation results, and integration examples. The prototype will provide a basis for assessing whether package identity resolution can improve the reliability of security information correlation across software supply-chain sources.