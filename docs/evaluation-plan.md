
# ClusterSupply Evaluation Plan

## 1. Evaluation Objectives

The evaluation will assess whether ClusterSupply can reliably correlate package metadata from different supply-chain sources and provide useful verification information to a Kubernetes deployment workflow.

The evaluation focuses on four areas:

1. Metadata ingestion and validation.
2. Package identity resolution.
3. Signature and provenance verification.
4. Kubernetes integration and failure handling.

## 2. Test Dataset

The initial evaluation dataset is planned to contain approximately 1,000–2,000 package records.

The dataset will include records with:

- Complete and incomplete package identifiers.
- Different PURL and CPE representations.
- Inconsistent package-version representations.
- Missing namespaces and source references.
- Duplicate package descriptions.
- Incomplete dependency information.
- Conflicting package attributes.
- Missing or incomplete provenance evidence.

The dataset will contain labelled package-record pairs to support objective evaluation of matching results.

The final dataset composition and labelling procedure will be documented in the evaluation report.

## 3. Evaluation Metrics

### 3.1. Package Identity Resolution

The following metrics will be used:

**Precision**

Measures the proportion of predicted matches that are correct.

**Recall**

Measures the proportion of actual matching pairs correctly identified by the mechanism.

**F1-score**

Provides a combined measure of precision and recall.

**Processing Time**

Measures the time required to process package records and produce identity-resolution results.

### 3.2. Metadata Ingestion

The evaluation will measure:

- Successful document parsing rate.
- Metadata extraction coverage.
- Validation error detection.
- Processing time for SBOM documents.

### 3.3. Verification

The evaluation will examine whether the system correctly distinguishes:

- Valid signatures and provenance evidence.
- Invalid verification results.
- Missing evidence.
- Unavailable verification services.

### 3.4. Kubernetes Integration

The evaluation will examine:

- Admission webhook response behavior.
- Correct application of configured policies.
- Handling of incomplete verification information.
- Handling of unavailable external services.
- Additional processing latency introduced by the integration.

## 4. Planned Test Scenarios

| Scenario | Description | Expected Behavior |
|---|---|---|
| S1 | Exact PURL match | High-confidence identity match |
| S2 | Same package with different identifier representations | Attribute-based comparison |
| S3 | Missing package identifier | Probable or unresolved result |
| S4 | Similar names from different ecosystems | Avoid incorrect association |
| S5 | Conflicting package versions | Conflict or unresolved result, according to evidence |
| S6 | Incomplete dependency metadata | Reduced evidence, explicit uncertainty |
| S7 | Invalid signature | Invalid verification status |
| S8 | Missing provenance | Missing verification status |
| S9 | Verification service unavailable | Unavailable status |
| S10 | Kubernetes deployment with incomplete verification | Apply configured deployment policy |

## 5. Performance Test Configurations

The prototype will be evaluated using progressively larger metadata collections.

| Test Configuration | Number of Package Records |
|---|---:|
| Small | 100 |
| Medium | 1,000 |
| Large | 5,000 |

Measurements will include processing time, memory consumption, and matching performance.

The test environment, software versions, hardware configuration, and dataset characteristics will be documented to support reproducibility.

## 6. Initial Evaluation Targets

The following values are preliminary project targets, not measured results:

| Metric | Initial Target |
|---|---:|
| Metadata extraction coverage | >= 95% |
| Matching precision | >= 95% |
| Matching recall | >= 90% |
| Dependency traceability | >= 90% |

These targets will be reviewed after the first implementation and initial test runs.

## 7. Reporting

The final evaluation report will include:

- Dataset description and preparation procedure.
- Test environment and software versions.
- Precision, recall, and F1-score.
- Processing time and memory consumption.
- Verification outcome analysis.
- Kubernetes admission behavior.
- Limitations and unresolved technical issues.

All reported experimental results will be distinguished from preliminary targets and design assumptions.
