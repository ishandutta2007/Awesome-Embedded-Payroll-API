# Awesome-Embedded-Payroll-API

## Top Embedded Payroll API Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Payroll Infrastructure, Tax Filing Automation & Self-Hosted Payroll Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Embedded Payroll API**. These tools help platforms embed payroll capabilities directly into their products—covering everything from API-first payroll infrastructure that handles tax calculation and money movement to open-source payroll engines that provide the calculation layer on your own infrastructure.

**Examples** include Gusto Embedded, Check, Zeal, Salsa, Finch, and Payroll Engine (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted payroll processing, open-source tax calculation, and community-driven payroll infrastructure—ideal for platforms seeking data sovereignty, avoiding per-employee-per-month fees that compound across worker counts, and maintaining full control over payroll logic. The open-source landscape is genuinely thin for **full payroll infrastructure** (which requires tax table updates and filing relationships), but functional for **calculation engines and reference implementations**: **Payroll Engine** provides an open-source framework for embedding payroll processing , **mcp-mayo** exposes payroll APIs as AI-callable tools , and **Nanopay Backend** demonstrates automated payroll calculation with statutory deductions .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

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

## Open-Source GitHub Projects

- **[Payroll Engine](https://github.com/payrollengine/payrollengine)**  
  **The most complete open-source framework for embedding payroll processing.** **Open-source (MIT)** framework for embedding payroll processing into larger software platforms—**listed as #1 in payroll APIs on MEFMobile with a 6.5 Free Open score** . **Self-hosted** on Linux, macOS, and Windows . **Provides the calculation engine** for payroll processing—not a full payroll service with tax filing or money movement. **Best for platforms wanting to embed payroll calculation logic** without building the engine from scratch—you supply tax rules, filing integrations, and payment rails.

- **[mcp-mayo](https://pypi.org/project/mcp-mayo/)**  
  **Open-source MCP server exposing payroll APIs as AI-callable tools.** **MIT licensed**, Python 3.10+ . **33 tools**—28 thin wrappers around MAYO Apollo endpoints plus 5 semantic compositions . **Three backend domains**: Foundation (人事), Attendance (差勤), and **Payroll (薪資勞健保)** . **Single API key** authenticates all three domains . **Semantic tool** `get_monthly_payroll_report` takes ISO `YYYY-MM` and returns a single-month salary/bonus roster . **Payroll-specific tools**: `get_monthly_labor_insurance`, `get_monthly_nhi`, `get_monthly_labor_pension`, `get_salary_insurance_detail`, `get_salary_bonus_list` . **Best for developers building AI agents** that need to query payroll data from MAYO Apollo HRM systems—not a payroll processor itself.

- **[Nanopay Backend](https://github.com/js-developer-codebase/Nanopay-Backend)**  
  **Open-source automated payroll SaaS backend for Indian micro-businesses.** **Node.js/Express**, MongoDB, **BullMQ/Redis** for background tasks . **Automated payroll engine** calculates basic, HRA, allowances, and **statutory deductions** . **Tenant isolation** middleware scopes database queries per business . **Background processing** for PDF generation and WhatsApp delivery . **OTP management** with Redis-backed temporary storage . **S3 storage** for document management with local mocking for development . **Swagger/OpenAPI documentation** . **RS256 JWT**, Helmet, Express Rate Limit security . **Best as a reference implementation** for automated payroll calculation with statutory deductions—not a multi-country payroll infrastructure.

### Additional Strong Open-Source Options

- **No open-source payroll infrastructure exists** — **Full payroll infrastructure requires tax table updates across jurisdictions, filing relationships with tax authorities, and money movement capabilities** that cannot be replicated by open-source software alone. Open-source projects handle the **calculation engine** (Payroll Engine), **AI tooling** (mcp-mayo), and **reference implementations** (Nanopay Backend), but the actual payroll processing, tax filing, and money movement remain commercial services.

**Frameworks for building custom systems**: The open-source path to embedded payroll is **calculation + integration**. Use **Payroll Engine** for the payroll calculation framework, **mcp-mayo** if you're integrating with MAYO Apollo HRM systems and need AI-agent access, or **Nanopay Backend** as a reference for Indian statutory payroll. For actual payroll processing with tax filing and money movement, **Check**, **Gusto Embedded**, or **Zeal** provide the infrastructure—no open-source project replicates their tax table maintenance or filing relationships.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded payroll platforms handle sensitive employee PII including SSNs, bank details, and tax withholding data; enforce encryption at rest and in transit, least-privilege access, and compliance with applicable payroll and data protection regulations.
- **Full payroll infrastructure cannot be open-sourced.** **Payroll requires jurisdiction-specific tax table updates, filing relationships with tax authorities, and money movement capabilities** that demand regulatory compliance and capital reserves. **Payroll Engine is a calculation framework**—it does not file taxes or move money . **Check, Gusto Embedded, and Zeal are the infrastructure**—they handle tax calculation, filing, and money movement, but **production access is gated behind partnership agreements and KYB verification** . **Finch is not a payroll processor**—it connects to existing payroll providers for data access . **Rippling and Unit are broader platforms** with payroll as one module among many . **Validate whether you need a full payroll infrastructure provider (Check, Gusto, Zeal), a data connectivity layer (Finch), or a calculation framework (Payroll Engine)** before committing.

---

**Made for platform engineers, fintech developers, and organizations building embedded payroll infrastructure.**  
Let's make embedded payroll APIs more open, auditable, and developer-friendly.
