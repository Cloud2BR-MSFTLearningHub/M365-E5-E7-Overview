# License Overview and Service Plan

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-12-01

----------

<details markdown>
<summary>References</summary>

- [Microsoft 365 Enterprise plans](https://www.microsoft.com/en-us/microsoft-365/enterprise)
- [Microsoft 365 licensing guidance](https://learn.microsoft.com/en-us/microsoft-365/commerce/licenses/subscriptions-and-licenses)
- [Microsoft 365 service descriptions](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-service-descriptions-technet-library)

</details>

## Objective

Define the functional and operational scope of Microsoft 365 E5 (Enterprise 5)
and Microsoft 365 E7 (Enterprise 7) before rollout.

## Important note on entitlements

Included capabilities can vary based on agreement type, region, and add-on
selection. Always validate final entitlement in Microsoft 365 service
descriptions and your commerce agreement.

## What these license bundles cover

| Area | Typical coverage in Microsoft 365 E5 (Enterprise 5) and Microsoft 365 E7 (Enterprise 7) programs |
| --- | --- |
| Productivity and collaboration | Core Microsoft 365 workloads and productivity capabilities |
| Identity and access | Microsoft Entra controls including Conditional Access and identity protection |
| Device and application management | Microsoft Intune policy and endpoint governance features |
| Security operations | Microsoft Defender investigation and response; validate Microsoft Sentinel requirements and costs separately |
| Compliance and data protection | Microsoft Purview policy, retention, and data governance controls |

## What is included in each license tier

The matrix below is a planning model used by this hub. Treat it as a rollout
guide and confirm exact product entitlement before production decisions.

For dedicated service-inclusion pages, see:

- [Microsoft 365 E5 (Enterprise 5) Included Services](microsoft-365-e5-included-services.md)
- [Microsoft 365 E7 (Enterprise 7) Included Services](microsoft-365-e7-included-services.md)

| Capability area | Microsoft 365 E5 | Microsoft 365 E7 |
| --- | --- | --- |
| Productivity | Enterprise apps and collaboration services; verify Teams variant. | E5 foundation; verify Teams variant. |
| Copilot | Microsoft 365 Copilot is available as a separately licensed add-on. | Microsoft 365 Copilot included for eligible users. |
| Identity and access | Microsoft Entra ID P2 for eligible users. | E5 plus Microsoft Entra Suite capabilities, subject to prerequisites and terms. |
| Agent governance | Agent 365 is separately available for eligible base licenses. | Microsoft Agent 365 included; agent consumption and integrations may incur additional charges. |
| Security and compliance | Advanced Defender and Purview capabilities, subject to offer and configuration. | E5 foundation plus applicable agent and identity capabilities; configuration remains necessary. |

Confirm current terms and service-plan requirements in the
[Microsoft comparison](https://learn.microsoft.com/en-us/copilot/plan/compare-copilot-e3-e5-e7).
See the [E7 guide](microsoft-365-e7-included-services.md) for decision and cost
examples. Service availability, capacity, and add-ons vary by agreement and region.

## How licensing works in practice

1. Purchase and subscription mapping:
	Map purchased stock-keeping unit (SKU (stock-keeping unit)) quantities to
	target user groups and phases.
2. Group-based assignment:
	Assign licenses through controlled groups to reduce manual errors and
	support staged rollout.
3. Service plan activation:
	Enable required service plans for each user cohort and suppress plans not
	yet in scope.
4. Policy enablement:
	Activate identity, endpoint, security, and compliance controls aligned to
	the assigned capabilities.
5. Validation and telemetry:
	Verify access, protection behavior, and workload health before expanding the
	next wave.
6. Optimization cycle:
	Reclaim unused assignments, tune service plans, and rebalance licensing mix
	by measured usage and business risk.

## Setup model by license wave

| Wave | License focus | Main outcome |
| --- | --- | --- |
| Wave 1 | Microsoft 365 E5 (Enterprise 5) pilot groups | Validate baseline controls and role readiness |
| Wave 2 | Microsoft 365 E5 (Enterprise 5) expansion | Scale policy coverage and support model |
| Wave 3 | E7 pilot cohorts with a defined need | Validate Copilot, identity governance, and agent oversight outcomes |
| Wave 4 | Mixed optimization | Tune assignment, cost efficiency, and control outcomes |

## Planning checkpoints

1. Confirm business outcomes and security outcomes for each license wave.
2. Map required service capabilities to user personas and regional policies.
3. Validate dependencies across identity, endpoint, messaging, and governance teams.
4. Publish a phased adoption schedule with measurable completion criteria.

## Common implementation risks

- Over-assigning licenses without activation sequencing.
- Enabling too many controls at once without pilot telemetry.
- Missing role and support readiness before broad assignment.
- Treating license assignment as completion instead of control activation.

## Decision checklist

- [ ] License objectives are approved by technical and business owners.
- [ ] Workload dependencies are documented.
- [ ] Rollout scope and exclusions are clear for phase one.