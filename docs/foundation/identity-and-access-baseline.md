# Identity and Access Baseline

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-08-04

----------

<details markdown>
<summary>References</summary>

- [Microsoft Entra documentation](https://learn.microsoft.com/en-us/entra/)
- [Plan a passwordless deployment](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-passwordless-deployment)
- [Conditional Access overview](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)

</details>

## Objective

Establish identity controls that protect access before enabling broader workloads.

## Baseline controls

| Control | Why it matters |
| --- | --- |
| Multi-Factor Authentication (MFA) | Reduces risk of credential theft and account takeover |
| Conditional Access (CA) | Applies risk-based policy decisions to sign-ins |
| Single Sign-On (SSO) | Improves usability while centralizing access governance |
| Privileged Identity Management (PIM) | Limits standing privilege and supports just-in-time elevation |

## Recommended sequence

1. Enforce Multi-Factor Authentication (MFA) for administrators first.
2. Roll out Conditional Access (CA) with report-only validation stages.
3. Expand Single Sign-On (SSO) integrations for high-impact applications.
4. Enable Privileged Identity Management (PIM) for privileged role governance.

## Readiness checks

- [ ] Emergency access accounts are tested.
- [ ] Identity logging and alerting are enabled.
- [ ] Access exception workflow is documented.