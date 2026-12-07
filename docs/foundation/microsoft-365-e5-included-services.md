# Microsoft 365 E5 (Enterprise 5) Included Services

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-08-04

----------

<details markdown>
<summary>References</summary>

- [Microsoft 365 E5 for Enterprise](https://www.microsoft.com/en-us/microsoft-365/enterprise/e5)
- [Microsoft 365 Enterprise plans](https://www.microsoft.com/en-us/microsoft-365/enterprise)
- [Microsoft 365 service descriptions](https://learn.microsoft.com/en-us/office365/servicedescriptions/)

</details>

## Objective

Provide a practical, operations-focused view of what is typically included in
Microsoft 365 E5 (Enterprise 5), and how those included services are activated
across rollout waves.

## Entitlement note

This page is a planning guide. Exact service entitlement can vary by agreement,
region, and add-on selection. Validate your final entitlement in official
service description documentation and your contract.

For Plan 1 and Plan 2 tier definitions, see
[Service Plans and License Tiers Explained](service-plans-and-license-tiers.md).

## Typical included services in Microsoft 365 E5 (Enterprise 5)

| Service domain | Typical included services and capabilities |
| --- | --- |
| Productivity and collaboration | Exchange Online, SharePoint Online, OneDrive for Business, Office applications, and Teams where included in the purchased offer |
| Identity and access | Microsoft Entra identity controls, Conditional Access, identity protection, privileged role workflows |
| Endpoint and application management | Microsoft Intune for device compliance, application protection, and configuration policy |
| Threat protection and detection | Microsoft Defender capabilities for endpoint, identity, and collaboration threat protection |
| Compliance and information governance | Microsoft Purview capabilities for classification, retention, data lifecycle, and investigation workflows |
| Analytics and reporting | Usage, security posture, and service health reporting for operational decision-making |

## Named Microsoft services to validate for Microsoft 365 E5 (Enterprise 5)

The following services are commonly documented as part of the Microsoft 365 E5
(Enterprise 5) service family. Availability, regional delivery, and individual
service plans must be confirmed in the tenant before assignment.

| Service area | Named Microsoft services | How the service is normally used |
| --- | --- | --- |
| Office applications | Microsoft 365 Apps for enterprise | Installs desktop productivity applications and enables managed update channels |
| Email and calendaring | Exchange Online Plan 2 | Provides enterprise mailbox, calendar, archive, and compliance-related email capabilities |
| Content and intranet | SharePoint Online Plan 2 | Stores team and intranet content with sharing and lifecycle controls |
| Personal work files | OneDrive for Business Plan 2 | Provides individual cloud storage, sharing controls, and content recovery options |
| Meetings and chat | Microsoft Teams, where included or separately licensed | Enables chat, meetings, calling integration, channels, and collaborative workspaces |
| Endpoint operating system | Windows 11 Enterprise | Provides enterprise device controls and Windows security capabilities for eligible devices |
| Device management | Microsoft Intune Plan 1 | Applies enrollment, configuration, compliance, and application protection policy |
| Identity and access | Microsoft Entra ID (Identity) Plan 2 | Supports Conditional Access, identity protection, privileged access, and identity governance features |
| Endpoint protection | Microsoft Defender for Endpoint Plan 2 | Detects, investigates, and responds to endpoint threats |
| Email and collaboration protection | Microsoft Defender for Office 365 Plan 2 | Protects email and collaboration workloads from phishing, malware, and unsafe links |
| Identity threat detection | Microsoft Defender for Identity | Detects suspicious identity activity and supports investigation workflows |
| Cloud application security | Microsoft Defender for Cloud Apps | Discovers cloud application use and applies cloud application security controls |
| Information protection | Microsoft Purview Information Protection | Applies sensitivity labels and protection to files and emails |
| Data protection | Microsoft Purview Data Loss Prevention | Detects and controls sensitive-data sharing across supported workloads |
| Records and retention | Microsoft Purview Data Lifecycle Management | Applies retention and disposition policies to governed content |
| Investigation and audit | Microsoft Purview Audit Premium and Microsoft Purview eDiscovery Premium | Supports advanced audit search, legal investigation, and evidence workflows |
| Business analytics | Power BI (Business Intelligence) Pro | Enables governed reporting and sharing for eligible users |

## Service plan activation example

For a pilot group, license assignment alone does not finish deployment. A typical
activation sequence is:

1. Assign Microsoft 365 E5 (Enterprise 5) to the pilot group.
2. Confirm the required Exchange Online, SharePoint Online, OneDrive for
	Business, Microsoft Intune, and Microsoft Entra service plans are enabled.
	If Teams is needed, verify the purchased Teams variant or separate license
	and enable the applicable service plan.
3. Apply Conditional Access, device compliance, and collaboration policies in
	report or pilot scope.
4. Configure Microsoft Defender and Microsoft Purview policies before enforcing
	them for all users.
5. Review service health, security alerts, adoption reports, and support cases
	before expanding the group.

## Included does not mean enabled

An included service can still require an administrator to complete tenant
configuration, configure a policy, grant a role, deploy a client, or assign a
separate capacity add-on. For example, a user can receive an eligible license
while Conditional Access, Microsoft Intune enrollment, Microsoft Teams policy,
or Microsoft Purview policy remains unconfigured.

## How included services work together

1. Identity establishes trust and sign-in controls.
2. Productivity services provide collaboration and content workflows.
3. Endpoint policies enforce managed and compliant device behavior.
4. Security services detect and contain malicious activity.
5. Compliance services protect sensitive information and preserve records.
6. Reporting closes the loop for tuning and optimization.

## Setup sequence for Microsoft 365 E5 (Enterprise 5)

| Phase | Focus | Outcome |
| --- | --- | --- |
| Phase 1 | Identity and access baseline | Secure sign-in and privileged role protections |
| Phase 2 | Endpoint and collaboration baseline | Managed devices and protected collaboration workloads |
| Phase 3 | Security and compliance expansion | Broader detection, response, and data governance coverage |
| Phase 4 | Optimization and operations | Improved efficiency, reduced risk, and measurable adoption quality |

## Practical checks before broad deployment

- [ ] Service plans required by policy are enabled for pilot users.
- [ ] Identity and endpoint baselines are validated before scale.
- [ ] Security and compliance policies are staged before enforcement.
- [ ] Support and operations teams are trained for each rollout phase.