
# Multi-Stage Package Identity Resolution (MPIR)

## 1. Purpose

The Multi-Stage Package Identity Resolution (MPIR) mechanism is designed to determine whether package records collected from different software supply-chain sources refer to the same software component.

The mechanism addresses differences in package identifiers, naming conventions, version representations, and metadata completeness.

MPIR is a proposed identity-resolution method. Its matching rules and confidence thresholds will be evaluated and calibrated during the project.

## 2. Input Data

Each package record may contain the following attributes:

| Attribute | Description |
|---|---|
| Package name | Declared software package name |
| Version | Package version |
| Ecosystem | Package ecosystem, such as npm, PyPI, or Maven |
| Namespace | Package namespace or vendor |
| PURL | Package URL identifier, if available |
| CPE | Common Platform Enumeration identifier, if available |
| Source repository | Repository or source reference |
| Dependencies | References to related packages |

Missing attributes are permitted. The mechanism must preserve information about missing values rather than silently replacing them with inferred values.

## 3. Processing Stages

### Stage 1. Metadata Normalization

The input records are normalized to support consistent comparison.

Normalization includes:

- Standardizing package-name representation.
- Parsing version information.
- Identifying package ecosystems.
- Extracting namespaces and source references.
- Preserving original identifiers.

Normalization must not remove meaningful distinctions between package versions or ecosystems.

### Stage 2. Exact Identifier Comparison

The mechanism checks available PURL and CPE identifiers.

Exact identifier matches provide strong evidence of package identity, but critical attributes must still be checked for contradictions.

### Stage 3. Attribute Comparison

When exact identifiers are missing or insufficient, the mechanism compares available attributes:

- Package name.
- Version.
- Ecosystem.
- Namespace.
- Source repository.

The comparison must account for differences in metadata representation.

### Stage 4. Dependency Analysis

Dependency references provide additional context for package comparisons.

The mechanism evaluates whether dependency information supports or contradicts a proposed match.

Dependency similarity is supporting evidence and must not independently establish package identity.

### Stage 5. Confidence Assessment

The mechanism calculates a matching confidence score from the available evidence.

The initial thresholds are:

| Confidence | Classification |
|---|---|
| >= 0.90 | Matched |
| >= 0.70 and < 0.90 | Probable |
| < 0.70 | Unresolved |

These values are initial calibration targets, not experimentally validated thresholds.

A critical contradiction in an identity-defining attribute produces a Conflict result independently of the confidence score.

## 4. Resolution Outcomes

### Matched

The available evidence supports a high-confidence association between the package records.

### Probable

The records are likely to describe the same component, but additional evidence is required.

### Unresolved

The available information is insufficient to establish a reliable association.

### Conflict

The records contain a critical contradiction that prevents them from being treated as the same package.

## 5. Evidence Preservation

For every comparison, the system should retain:

- Original package records or source references.
- Normalized attribute values.
- Identifiers used during comparison.
- Available dependency evidence.
- Matching confidence and classification.
- Reasons for unresolved or conflicting outcomes.

This information makes identity-resolution decisions traceable and supports subsequent evaluation.

## 6. Separation from Trust Verification

MPIR determines package identity, not package authenticity.

Signature and provenance verification are performed separately using existing tools such as Sigstore and in-toto.

A successful identity match must not be interpreted as evidence that a package is authentic, untampered, or produced by a trusted source.

## 7. Evaluation Considerations

The mechanism will be evaluated using labelled package-record pairs that include:

- Exact identifier matches.
- Different identifier representations.
- Missing identifiers.
- Inconsistent version information.
- Similar package names from different ecosystems.
- Duplicate and incomplete metadata.
- Conflicting dependency references.

Precision, recall, F1-score, and processing time will be used to assess the mechanism.

The final matching thresholds will be selected based on the observed balance between false associations and unresolved records.
