# Service Plans and License Tiers Explained

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-08-04

----------

<details markdown>
<summary>References</summary>

- [Microsoft 365 licensing guidance](https://learn.microsoft.com/en-us/microsoft-365/commerce/licenses/subscriptions-and-licenses)
- [Microsoft 365 service descriptions](https://learn.microsoft.com/en-us/office365/servicedescriptions/)
- [Microsoft 365 E5 for Enterprise](https://www.microsoft.com/en-us/microsoft-365/enterprise/e5)
- [Microsoft 365 E7 for Enterprise](https://www.microsoft.com/en-us/microsoft-365/enterprise/e7)
- [Microsoft Intune licensing plans](https://learn.microsoft.com/en-us/intune/fundamentals/licensing)

</details>

## Objective

Explain service-plan labels such as Plan 1 and Plan 2, how they relate to a
Microsoft 365 E5 (Enterprise 5) or Microsoft 365 E7 (Enterprise 7) license,
and what administrators must configure after assignment.

## The essential distinction

A subscription license is the commercial product assigned to a user. A service
plan is an individual workload entitlement inside that product. For example, a
Microsoft 365 E5 (Enterprise 5) assignment can contain separate service plans
for Exchange Online, Microsoft Intune, Microsoft Defender, and Microsoft
Purview capabilities.

| Term | Meaning | Example |
| --- | --- | --- |
| License | Product assigned to a user | Microsoft 365 E5 (Enterprise 5) |
| Service plan | Individual workload entitlement within a license | Exchange Online Plan 2 |
| Feature | Function configured within an enabled service plan | Mailbox archive, Conditional Access policy, or retention label |
| Add-on | Separately purchased capability that extends a base license | Extra security capacity, calling capability, or storage |

## What Plan 1 and Plan 2 mean

Plan 1 and Plan 2 are Microsoft product-tier labels. They are not universal
levels that mean the same thing for every service. Plan 2 usually has a broader
feature set than Plan 1 within the same product family, but the exact difference
must be checked in that service's official description.

| Service family | Plan 1 (foundational tier) | Plan 2 (advanced tier) | Administrative takeaway |
| --- | --- | --- | --- |
| Exchange Online | Enterprise email, calendar, and baseline mailbox capabilities | Broader mailbox, archive, compliance, and governance capability set | Confirm mailbox, archive, and retention configuration separately |
| SharePoint Online | Core site, document, sharing, and collaboration capabilities | Expanded enterprise content, governance, and administration capabilities | Configure site sharing, lifecycle, and external-access rules after assignment |
| OneDrive for Business | Core personal work-file storage and sharing | Broader enterprise storage, recovery, and governance capabilities | Apply sharing, retention, and device access policy after assignment |
| Microsoft Intune | Device enrollment, compliance, configuration, and application management baseline | Intune Plan 2 adds advanced endpoint capabilities to Plan 1; the Intune Suite includes Plan 2 and additional capabilities | Check the current Intune licensing guide and tenant catalog for feature, add-on, and entitlement requirements |
| Microsoft Defender for Endpoint | Product-specific lower tier may provide foundational endpoint protection | Plan 2 commonly represents advanced endpoint detection, investigation, and response capability | Connect devices, configure protection policies, and validate alert operations |
| Microsoft Defender for Office 365 | Plan 1 commonly focuses on baseline protection for email and collaboration | Plan 2 commonly adds richer investigation, simulation, automation, and response workflows | Configure anti-phishing, safe-link, safe-attachment, and investigation workflows |
| Microsoft Entra ID (Identity) | Plan 1 commonly provides enterprise access and application control features | Plan 2 commonly adds identity protection, privileged governance, and advanced identity capabilities | Assign roles and deploy Conditional Access before relying on the entitlement |

## Why Plan 2 is not automatically enabled

A Plan 2 entitlement does not automatically configure the advanced capability.
For example:

1. Exchange Online Plan 2 needs mailbox, archive, and compliance configuration.
2. Microsoft Defender for Endpoint Plan 2 needs device onboarding and security
   policy deployment.
3. Microsoft Defender for Office 365 Plan 2 needs protection policies and
   investigation workflow configuration.
4. Microsoft Entra ID (Identity) Plan 2 needs role assignment and Conditional
   Access, identity protection, or privileged governance configuration.
5. Microsoft Purview capabilities need labels, data loss prevention rules,
   retention policy, or investigation role configuration.

## How to inspect service plans in the tenant

1. Open the Microsoft 365 admin center.
2. Go to Billing, then Your products.
3. Select the Microsoft 365 E5 (Enterprise 5) or Microsoft 365 E7 (Enterprise
   7) subscription.
4. Open the product or license details to review the available service plans.
5. Review a representative user under Active users and Licenses and apps to
   confirm which service plans are enabled for that user.
6. Record the confirmed service-plan list in the internal service catalog,
   including owner, rollout status, required policy, and support path.

## Service-plan assignment patterns

| Pattern | When to use it | Risk to manage |
| --- | --- | --- |
| Full plan assignment | Small pilot or fully standardized workforce | Unnecessary exposure to services not yet governed |
| Group-based selective plans | Phased deployment by persona, region, or role | Inconsistent group membership and entitlement drift |
| Security-first assignment | High-risk users or administrators | Access disruption if dependencies are not tested |
| Compliance-first assignment | Regulated users and sensitive data owners | Policy noise if classification and user education are incomplete |

## Planning guidance

- Use Plan 1 and Plan 2 names only in the context of their own service family.
- Verify whether an advanced service is included, disabled, or separately
  purchased before publishing it as available.
- Treat service-plan enablement, policy configuration, and operational ownership
  as separate delivery tasks.
- Revalidate the catalog after licensing, regional availability, or Microsoft
  product changes.
