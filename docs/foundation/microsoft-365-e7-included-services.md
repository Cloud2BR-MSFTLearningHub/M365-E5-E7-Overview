# Microsoft 365 E7 (Enterprise 7) Included Services

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-12-01

----------

<details markdown>
<summary>References</summary>

- [Microsoft 365 E7 for enterprise](https://www.microsoft.com/en-us/microsoft-365/enterprise/e7)
- [Compare Copilot in Microsoft 365 E3, E5, and E7](https://learn.microsoft.com/en-us/copilot/plan/compare-copilot-e3-e5-e7)
- [Microsoft Entra licensing](https://learn.microsoft.com/en-us/entra/fundamentals/licensing)
- [Microsoft Agent 365 overview](https://learn.microsoft.com/en-us/microsoft-agent-365/overview)
- [Manage agents in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/manage-copilot-agents-integrated-apps)
- [Microsoft 365 Resources for Agents](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-365-resources-for-agents)
- [Microsoft 365 service descriptions](https://learn.microsoft.com/en-us/office365/servicedescriptions/)

</details>

## What E7 is and why it matters

Microsoft 365 E7 combines Microsoft 365 E5, Microsoft 365 Copilot, Microsoft
Entra Suite, and Microsoft Agent 365 in one offer. This matters when an
organization wants to use work-grounded AI and agents alongside enterprise
identity, security, and information governance, rather than evaluating each
capability in isolation. E7 is an offer, not an automatic security or
compliance configuration.

**E5 is already an advanced suite.** E7 is not simply a larger-enterprise
version of E5 or a guarantee of higher limits. Its distinguishing additions
include Copilot, Entra Suite, and Agent 365. A separately licensed combination
may also meet a cohort's needs; compare the applicable offers and agreement.

!!! important "Validate your entitlement"
    Check your contract, region, cloud, seat eligibility, service plans,
    prerequisites, and the current Microsoft product terms before purchase or
    rollout. E7 and E7 without Teams are distinct offers. The product catalog
    and service limits can change. Do not assign both E5 and E7 to the same
    user merely because E7 includes E5; review existing assignments and
    dependent add-ons before making any change.

## E5 and E7 at a glance

| Area | Microsoft 365 E5 | What E7 adds or changes |
| --- | --- | --- |
| Productivity and collaboration | Enterprise apps and services, subject to the purchased offer | Builds on E5; verify whether the offer includes Teams. |
| Work-grounded AI | Copilot Chat is available for eligible subscriptions; Microsoft 365 Copilot is separately licensed. | Includes Microsoft 365 Copilot for eligible E7 users; usage remains subject to permissions, prerequisites, and service terms. |
| Identity and access | Includes Microsoft Entra ID P2 for eligible users. | Adds Microsoft Entra Suite, including identity governance and secure access capabilities, with their own deployment prerequisites. |
| Agents | Some agent experiences and add-ons are available separately. | Includes Microsoft Agent 365 for agent management and governance; not every agent, integration, or consumption charge is included. |
| Security and compliance | Advanced Defender and Purview capabilities are already part of E5, subject to entitlement. | Builds on E5 and adds agent governance and identity capabilities; configuration and applicable licenses remain necessary. |

This is a decision aid, not a feature-by-feature contract. Use Microsoft's
[comparison](https://learn.microsoft.com/en-us/copilot/plan/compare-copilot-e3-e5-e7)
and your agreement to confirm the exact rights for each affected user.

## How the components work together

```text
Users and approved agents
          |
          v
Microsoft Entra: identity, access policy, governance
          |
          v
Microsoft 365 Copilot and approved agent experiences
          |
          v
Microsoft 365 apps and authorized organizational data
          |
          +--> Defender and Purview: protection, audit, and governance
          +--> Agent 365: agent inventory, management, and oversight
```

The diagram is a logical view, not a literal network path. Copilot accesses
information according to existing permissions; it does not fix oversharing.
Agent integrations can introduce additional permissions and data flows that
require review. Administrators must configure policies, onboard workloads, and
establish operational ownership.

## Service areas and business value

| Component | Why it can matter | Example and implementation check |
| --- | --- | --- |
| Microsoft 365 E5 foundation | Brings together productivity, advanced security, and compliance capabilities. | Onboard endpoints to Defender, configure Purview labels and DLP, and validate incident and investigation processes. |
| Microsoft 365 Copilot | Helps licensed users work with authorized organizational information in supported experiences. | Pilot a meeting-summary or document-drafting workflow; verify permissions, data quality, user training, and supported apps. |
| Microsoft Entra Suite | Adds identity governance and secure access capabilities beyond Entra ID P2. | Pilot access reviews and lifecycle governance, or evaluate Private Access and Internet Access for a defined application and user group. |
| Microsoft Agent 365 | Supports an operating model for discovering, managing, and governing agents across the organization. | Establish an agent inventory, owner, approval process, permission review, and monitoring workflow before broad availability. |
| Defender and Purview | Help protect users, devices, and data and support governance of AI use where supported. | Test sensitivity labels, DLP, alert handling, and audit requirements against representative data and eligible workloads. |

See [Microsoft Entra licensing](https://learn.microsoft.com/en-us/entra/fundamentals/licensing)
for the current suite components and feature-level requirements. Network
access, connectors, and governance features require design and configuration;
do not assume that assigning E7 turns them on.

## Decide whether E7 is right for a persona

| Situation | Planning direction |
| --- | --- |
| Users need Copilot, Entra Suite, and agent governance | Evaluate E7 as an integrated per-user offer and compare it with your existing licenses and negotiated pricing. |
| Users need E5 security but not the E7 additions | E5 may be a better fit; evaluate specific add-ons only where needed. |
| A small group needs one additional capability | Compare E5 plus the applicable standalone add-on with E7 for that group. Confirm prerequisite and assignment rules. |
| Organization has inconsistent data permissions or no agent owner | Address readiness first; a license alone does not remove oversharing or establish governance. |

Use a mixed-license strategy where appropriate. Involve procurement, security,
identity, compliance, business owners, and support before changing assignments.
Do not treat a user being in a regulated business unit as sufficient evidence
that E7 is required.

### Cost and value worksheet

For each cohort, estimate eligible users, the current net per-user cost, the
proposed E7 or E5-plus-add-ons cost, and any separate consumption, deployment,
training, support, or migration costs. Avoid double-counting licenses that
will be replaced. Compare like-for-like Teams variants and contract terms.

```text
Incremental annual cost =
  (proposed annual subscription cost - current annual subscription cost)
  + incremental implementation, support, and consumption costs
```

Record assumptions and use actual contract quotes; list prices and availability
vary. Compare the incremental cost with measured outcomes such as adoption,
access-review completion, controlled agent deployment, time saved on defined
tasks, and incident or support trends. Do not assume savings or security
improvements before testing.

## Prerequisites and rollout

1. **Inventory:** Record current subscriptions, enabled service plans,
   add-ons, renewal dates, Teams variants, and affected users. Resolve
   conflicting assignments and record rollback steps.
2. **Prepare identity and data:** Verify identity health, administrator roles,
   emergency access, Conditional Access, site and file permissions, external
   sharing, labels, and data ownership. Review overshared content before a
   work-grounded Copilot pilot.
3. **Choose a controlled pilot:** Select representative users and one or two
   measurable workflows. Assign eligible licenses through the organization's
   approved process; confirm service-plan dependencies and sufficient seats.
4. **Configure, not just assign:** Enable and test the selected Copilot,
   identity governance, access, agent, Defender, and Purview controls in
   supported admin centers. Use least privilege and change management.
5. **Validate and measure:** Test both allowed and denied access using
   non-sensitive sample data, review agent permissions and audit signals,
   check licensing errors, and collect user and service-desk feedback.
6. **Expand or roll back:** Document go/no-go criteria, owners, known issues,
   and a rollback path before expanding. Recheck entitlements and policies
   after service changes.

Start with [tenant readiness](../implementation/tenant-readiness-and-prerequisites.md)
and the [deployment wave plan](../implementation/deployment-and-adoption-wave-plan.md).
An E5 deployment is not a mandatory prerequisite to assigning E7, although an
existing E5 baseline can inform the migration.

## Hands-on validation scenarios

Use a test tenant or an approved pilot with synthetic data. Results depend on
the current product, permissions, and configuration.

| Scenario | Steps | Expected evidence |
| --- | --- | --- |
| Copilot access boundaries | Grant one test user access to a sample document; deny a second user. Ask each to find or summarize it. | Authorized user can access the content; denied user cannot retrieve it. Investigate sharing and indexing if behavior differs. |
| Identity governance | Configure an access review for a pilot group, assign reviewers, and complete a review. | Reviewer decision, resulting access, and audit record match the approved policy. |
| Agent oversight | Register or review an approved test agent, identify its owner and permissions, then restrict its availability to the pilot. | Inventory entry, approval decision, access scope, and support owner are recorded. |
| Data protection | Label a test file and evaluate a DLP policy in simulation or test mode before enforcement. | The label and policy match the intended scenario; false positives are reviewed before enforcement. |

## Cost and licensing boundaries

- E7 does not mean every Microsoft product, premium integration, or additional
  service is included. For example, validate Teams calling requirements,
  add-ons, and network or third-party dependencies separately.
- Agent usage and resources can be metered. Review current
  [agent resource billing](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-365-resources-for-agents),
  consumption rules, budgets, and applicable Copilot Studio terms before
  production; included agent governance is not unlimited agent consumption.
- Review current Security Copilot capacity and eligibility rather than assuming
  unlimited use. Microsoft may change included capacity, limits, and terms.
- Different clouds, countries, user types, and deployment scenarios can have
  different availability or licensing requirements. Consult Microsoft and
  your licensing partner for your circumstances.

## Operational checklist

- [ ] Personas, offer variants, existing add-ons, and seat counts are documented.
- [ ] Data access and sharing are reviewed before Copilot is enabled.
- [ ] Each agent has an owner, an approved purpose, and reviewed permissions.
- [ ] Identity, security, compliance, and support owners have tested their controls.
- [ ] Pilot success measures, consumption monitoring, and rollback criteria are agreed.
- [ ] Service-plan assignments and current product terms are reviewed regularly.

Continue with the [E5 services guide](microsoft-365-e5-included-services.md)
and [license and service-plan overview](license-overview-and-service-plan.md).
