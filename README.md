<p align="center">
  <img src="assets/banner.svg" alt="Awesome Embedded Payroll API — Curated List of SaaS Platforms, Tax Filing Engines & Open-Source Payroll Projects" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Embedded-Payroll-API/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Embedded-Payroll-API/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Embedded-Payroll-API?style=flat-square" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follo" /></a>
</p>

# 🚀 Awesome Embedded Payroll API

**Curated List of Embedded Payroll APIs, SaaS Platforms, Tax Filing Automation & Open-Source Payroll Engines**  
*Last updated: December 2026*

This repository tracks the top **SaaS platforms** and **open-source projects** for **Embedded Payroll APIs** and **HRIS/payroll infrastructure**. Whether you are building a vertical SaaS platform, a B2B marketplace, or a fintech product, these tools help you embed payroll calculation, tax withholding, compliance, and money movement directly into your application.

**Key categories covered:** API-first embedded payroll infrastructure (Gusto Embedded, Check, Zeal, Salsa, Deel Embedded), unified HRIS/payroll APIs (Finch), BaaS/embedded finance (Unit), and open-source payroll engines (Frappe HR, Horilla HRMS, Payroll Engine, Nanopay Backend).

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official documentation.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [💼 SaaS / Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The **embedded payroll** sector sits at the intersection of the **$100.2B+ embedded finance market** (2025, growing >16% CAGR) and the **$32B–$35B global payroll & HR solutions market** (2025–2026). Structurally, the market is **highly fragmented at the application layer**—driven by thousands of vertical SaaS platforms and hyper-local tax/labor regulations—while the **underlying API infrastructure layer is moderately concentrated** among a handful of specialized developer-first enablers (such as Check, Gusto Embedded, Zeal, and Salsa).

## 💼 SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Deel Embedded](https://www.deel.com/embedded/)** | Global payroll infrastructure on owned entities across 120+ countries with full API control and no extra API/white-label surcharges. | Global Payroll starts at **$29 PEPM** (Contractor Management **$49/mo**, EOR **$599 PEPM**; no extra embedded API fee). | Deel HR free for up to **200 people**; Embedded/Global Payroll has no free production tier (demo/sandbox via partner onboarding). | **$17.3B** valuation (~$1.4B–$1.5B ARR) |
| **[Rippling](https://www.rippling.com/)** | Unified HR, IT, and Finance platform with APIs and embeddable onboarding, pay, and billing components. | Starts at **$35–$40/mo base + $8 PEPM** (Core HRIS) + **~$7–$8 PEPM** (Payroll add-on). | No free forever plan; **6 months free** for eligible US VC-backed startups (no general self-serve free trial). | **$16.8B** valuation (>$1B ARR) |
| **[Gusto Embedded Payroll](https://gusto.com/embedded-payroll)** | Embeddable full-service US payroll API with OAuth2 authentication, tax filing, and compliance. | Partner-negotiated (no public flat rate; custom base + PEPM/revenue-share). | **Free developer sandbox** (unlimited simulated payroll runs; no live money movement or tax filings). | **$9.3B** valuation (>$1B revenue) |
| **[Unit](https://unit.co/)** | Financial infrastructure (BaaS) platform with OAuth 2.0 APIs, open-source SDKs, and brandable UI components. | Partner-negotiated (custom setup + ACH/wire/card usage fees + interchange share). | **Free developer sandbox** (simulated accounts, cards, and API calls; no live money movement). | **$1.2B** valuation (~$36.5M est. ARR; $100B+ annual tx volume) |
| **[Check](https://checkhq.com/)** | Payroll-as-an-API for US software platforms with versioned JSON REST, idempotency, and MCP/AI tooling. | Partner-negotiated (tiered PaaS/usage fees; partners typically charge end-users **$6–$10 PEPM**). | **Instant free developer sandbox** (simulated payroll runs & tax calculations; production requires KYB). | **$725M** valuation ($119M raised) |
| **[Finch](https://www.tryfinch.com/)** | Unified employment API for standardized read/write access across 250+ HRIS, payroll, and benefits providers. | Starter plan **$65/connection/month** (max 15 connections, read-only, 24 providers); Pro/Premier custom. | **Free developer sandbox** (mocked/test connections; no free production tier). | **$134M–$190M+** est. valuation (~$25M–$27M est. ARR) |
| **[Salsa](https://salsa.dev/)** | Embedded payroll infrastructure for US and Canada with REST/GraphQL APIs, webhooks, and Salsa Express UI. | Partner-negotiated (base fee + PEPM + money-movement revenue share). | **Partner-gated sandbox** (freemium self-serve evaluation; production requires partner approval). | **$30M** total funding (Series A $20M in Apr 2025; valuation undisclosed) |
| **[Zeal Embedded Payroll](https://zeal.com/)** | API-first embedded payroll for vertical SaaS, staffing, and gig platforms with instant payouts and paycards. | Quote-based **PEPM / per-contractor-per-month** + platform fee + add-ons (Instant Pay, Paycards). | **Free Test Mode** (full API access against simulated data, 0 live payroll runs, $0/mo). | **$27M–$29M** total funding (~$6.5M est. ARR; valuation undisclosed) |

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[Frappe HR](https://github.com/frappe/hrms)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/hrms?style=social&color=white)](https://github.com/frappe/hrms/stargazers)  
  **Full-featured open-source HR and payroll software built on the Frappe Framework.** Includes salary structures, payroll entry, tax slabs, leave/attendance integration, and multi-currency support—ideal for teams wanting a complete self-hosted HR & payroll suite.

- **[Horilla HRMS](https://github.com/horilla-opensource/horilla)** [![GitHub_Stars](https://img.shields.io/github/stars/horilla-opensource/horilla?style=social&color=white)](https://github.com/horilla-opensource/horilla/stargazers)  
  **Open-source HR management system with built-in payroll calculation.** Covers attendance, leave, asset management, and automated payslip generation with configurable allowances and deductions.

- **[Payroll Engine](https://github.com/payrollengine/payrollengine)** [![GitHub_Stars](https://img.shields.io/github/stars/payrollengine/payrollengine?style=social&color=white)](https://github.com/payrollengine/payrollengine/stargazers)  
  **Open-source (MIT), API-first framework for embedding regulation-driven, multi-country payroll processing.** Self-hosted on Linux, macOS, and Windows. Provides the calculation engine—you supply tax rules, filing integrations, and payment rails.

- **[Nanopay Backend](https://github.com/js-developer-codebase/Nanopay-Backend)** [![GitHub_Stars](https://img.shields.io/github/stars/js-developer-codebase/Nanopay-Backend?style=social&color=white)](https://github.com/js-developer-codebase/Nanopay-Backend/stargazers)  
  **Open-source automated payroll SaaS backend for Indian micro-businesses.** Built with Node.js/Express, MongoDB, and BullMQ/Redis; calculates basic, HRA, allowances, and statutory deductions with tenant isolation and Swagger/OpenAPI docs.

- **[mcp-mayo](https://pypi.org/project/mcp-mayo/)**  
  **Open-source (MIT) MCP server exposing payroll APIs as AI-callable tools.** Python 3.10+ with 33 tools wrapping MAYO Apollo HRM endpoints across Foundation, Attendance, and Payroll domains.

## 🤝 How to Contribute

1. Fork the repo.
2. Add or edit entries in `README.md` (follow the existing table/list format).
3. Include: name, link, concise factual description, and pricing/star details.
4. Submit a PR with a short explanation.

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded payroll platforms handle sensitive employee PII (SSNs, bank details, tax withholding); enforce encryption at rest and in transit, least-privilege access, and regulatory compliance.
- **Full payroll infrastructure cannot be open-sourced.** Tax table updates across jurisdictions, filing relationships with tax authorities, and money movement require regulatory compliance and capital reserves.

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Embedded-Payroll-API&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Embedded-Payroll-API&type=date&legend=top-left)

## 💖 Support

Thank you for visiting **Awesome Embedded Payroll API**! If you found this resource helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team and developer community
- ☕ **[Sponsor / Buy me a coffee on GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**

---

**Made for platform engineers, fintech developers, and organizations building embedded payroll infrastructure.**

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Embedded-Payroll-API&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Embedded-Payroll-API_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Embedded-Payroll-API_growth.svg">
  </picture>
</a>
