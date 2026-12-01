# Microsoft 365 E5 (Enterprise 5) and E7 (Enterprise 7) Overview

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-12-01

----------

> This repository provides demos and practical guidance for Microsoft 365 E5
(Enterprise 5) and Microsoft 365 E7 (Enterprise 7) setup across enterprise
scenarios.

> [!IMPORTANT]
> Disclaimer:
> These demos are intended as a guide. For official guidance, support, or more
detailed information, please refer to Microsoft official documentation or
contact Microsoft directly.

## Why consider Microsoft 365 E7?

E7 combines Microsoft 365 E5 with Microsoft 365 Copilot, Microsoft Entra Suite,
and Microsoft Agent 365. It can help organizations bring work-grounded AI,
identity governance, and agent oversight together on an existing security and
compliance foundation. E5 remains a strong option for users who do not need
those additions; compare E7 with E5 plus the applicable add-ons for each persona.

Start with the [E7 guide](docs/foundation/microsoft-365-e7-included-services.md)
for a comparison, architecture, rollout checklist, pilot scenarios, and cost
considerations. Entitlements, Teams variants, and consumption charges vary;
verify your agreement and current Microsoft product terms.

## Local validation

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
mkdocs build --strict
```

## Local preview

```powershell
mkdocs serve
```

## Publish model

Pushes to `main` trigger GitHub Actions and publish this hub to GitHub Pages.

## Primary references

- [Microsoft 365 Enterprise plans](https://www.microsoft.com/en-us/microsoft-365/enterprise)
- [Microsoft 365 licensing guidance](https://learn.microsoft.com/en-us/microsoft-365/commerce/licenses/subscriptions-and-licenses)
- [Office and Microsoft 365 service descriptions](https://learn.microsoft.com/en-us/office365/servicedescriptions/)

<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1314-limegreen" alt="Total views">
  <p>Refresh Date: 2026-04-08</p>
</div>
<!-- END BADGE -->
