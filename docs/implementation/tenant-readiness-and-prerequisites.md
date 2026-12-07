# Tenant Readiness and Prerequisites

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-12-01

----------

<details markdown>
<summary>References</summary>

- [Set up your Microsoft 365 tenant](https://learn.microsoft.com/en-us/microsoft-365/admin/setup/setup)
- [Microsoft 365 admin center overview](https://learn.microsoft.com/en-us/microsoft-365/admin/admin-overview/admin-center-overview)
- [Microsoft 365 network connectivity principles](https://learn.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-network-connectivity-principles)

</details>

## Objective

Validate the environment before assigning Microsoft 365 E5 (Enterprise 5) and
Microsoft 365 E7 (Enterprise 7) capability sets.

## Prerequisite domains

| Domain | Required readiness |
| --- | --- |
| Identity | Directory health, synchronization posture, and role model |
| Network | Connectivity, proxy path, and endpoint allow-list posture |
| Endpoint | Device enrollment model and baseline compliance settings |
| Operations | Service desk process and change calendar readiness |

## Additional E7 readiness

| Domain | Pilot preparation |
| --- | --- |
| Entitlement | Confirm E7 seat availability, Teams variant, enabled service plans, existing add-ons, and group-assignment errors. |
| Copilot data access | Review SharePoint and OneDrive permissions, external sharing, sensitive data, and oversharing before work-grounded AI use. |
| Agent governance | Define agent owners, approval, access reviews, lifecycle, incident response, and consumption budgets. |
| Entra Suite | Identify the identity governance and secure access scenarios to pilot; validate prerequisites, roles, and rollback. |

Use the [E7 guide](../foundation/microsoft-365-e7-included-services.md) for
pilot tests and licensing boundaries.

## Setup checklist

- [ ] Tenant domains and identity source are validated.
- [ ] Administrative roles and break-glass process are approved.
- [ ] Security baselines are staged for pilot assignment.
- [ ] Communication and support plan is scheduled with stakeholders.