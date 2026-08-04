# Compliance and Data Protection Controls

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-08-04

----------

<details markdown>
<summary>References</summary>

- [Microsoft Purview compliance portal](https://learn.microsoft.com/en-us/purview/purview-compliance-portal)
- [Data Loss Prevention (DLP) overview](https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp)
- [Retention and records management](https://learn.microsoft.com/en-us/purview/retention)

</details>

## Objective

Apply policy controls that protect sensitive data and satisfy compliance obligations.

## Control domains

| Domain | Typical control set |
| --- | --- |
| Data classification | Sensitivity labels and data inventory standards |
| Data Loss Prevention (DLP) | Policy conditions and action rules across workloads |
| Retention | Lifecycle policy and disposition workflow |
| Audit and investigation | Event tracking and evidence preservation |

## Governance sequence

1. Define data classes and regulatory requirements.
2. Stage Data Loss Prevention (DLP) policies in simulation mode.
3. Enforce retention controls by content type and region.
4. Review alerts and tune false-positive thresholds.

## Governance checkpoints

- [ ] Data owners are identified for all critical repositories.
- [ ] Exception process is approved and documented.
- [ ] Alert triage service-level objective is defined.