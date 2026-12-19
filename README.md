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

- **[Gusto Embedded Payroll](https://gusto.com/embedded-payroll)**  
  **Embeddable full-service US payroll API with a free demo environment.** **OAuth2 authentication** with system access tokens for provisioning companies and per-company access tokens for payroll operations . **Free demo/sandbox environment** for developers—production requires partnership pre-approval and commercial/security/implementation review . **No free version or free trial** for production; pricing is partner-negotiated (not publicly listed) . Best for platforms wanting Gusto's proven US payroll engine with a self-serve sandbox for evaluation.

- **[Check](https://checkhq.com/)**  
  **Payroll-as-an-API for software platforms with instant sandbox access.** **Bearer API key** authentication with separate sandbox and live environments—sandbox key is instant, live key requires approval . **Clean versioned JSON REST** with idempotency and strong docs; supports creating companies/employees, running payrolls, and tax filing . **Production go-live is gated** behind a partnership/commercial agreement and company bank/tax verification (KYB) . **No published pricing**; partner/platform pricing is negotiated . Best for platforms wanting US payroll infrastructure with a sandbox that works immediately.

- **[Zeal Embedded Payroll](https://zeal.com/)**  
  **Embedded payroll with transparent Test Mode and per-worker production pricing.** **Test Mode is free**—full API access against simulated data, no payroll runs, no money moved, no per-worker charges . **Production pricing**: **per-employee-per-month (PEPM) and per-contractor-per-month fees** for active paid workers, layered on a platform/partner fee; rates are sales-quoted . **Add-ons**: Instant Pay (per transfer/enrolled worker), Paycards (per enrolled paycard) . **No free plan or trial** for production . Best for platforms wanting a free sandbox with clear per-worker production pricing.

- **[Salsa](https://salsa.dev/)**  
  **Embedded payroll infrastructure for US and Canada with REST and GraphQL APIs.** **Embeddable UI components (Salsa Express)** for native payroll experiences; **real-time webhooks** for payroll events . **Partner-gated API access**—sandbox and production Bearer API keys issued to approved platform partners . **Freemium pricing model** with self-serve signup and try-now capability, but production is partner-gated . Best for platforms targeting both US and Canadian payroll with embeddable UI components.

- **[Finch](https://www.tryfinch.com/)**  
  **Unified employment API providing standardized read and write access to HRIS, payroll, and benefits systems.** **Single integration across hundreds of providers** (ADP, Gusto, Paychex, and more) . **Finch Connect** handles end-user authorization via OAuth . **Freemium pricing** with self-serve signup and try-now capability . **Not a payroll processor**—it connects to existing payroll providers rather than running payroll itself . Best for platforms wanting unified payroll data access across many providers without building individual integrations.

- **[Rippling](https://www.rippling.com/)**  
  **Unified HR, IT, and Finance platform with embedded payroll capabilities.** **API and embeddable components**—developers can embed onboarding, pay, and billing into their own app with API reference and changelog . **No published payroll price**—plans start at **$8 per employee per month plus a base fee it does not state**; payroll, benefits, time tracking, and expenses are each priced separately . **No free plan or trial**; 6 months free for eligible US VC-backed startups . Best for platforms already in the Rippling ecosystem wanting payroll alongside HR and IT.

- **[Unit](https://unit.co/)**  
  **Financial infrastructure platform with embedded payroll capabilities.** **API authenticated with OAuth 2.0 Bearer Tokens**, customer tokens, simulations, and open-source SDKs . **Brandable UI components** for web, React Native, Android, and iOS . **Custom pricing**—no published subscription price, free plan, or trial; pricing available on request . **US-only** supported region . **Partner-bank model**—Unit is a fintech company, not a bank . Best for platforms wanting banking, cards, and payroll in one BaaS stack—but budgeting requires a commercial conversation.

- **[Deel Embedded](https://www.deel.com/embedded/)**  
  **Global payroll infrastructure with no additional platform or API fees.** **Runs on Deel's own infrastructure**—owned entities, internal payroll engine, and internal compliance operations; **no third-party network** behind the platform . **120+ countries** for in-house payroll and global contractor management . **No extra platform fee, white-label fee, or API access fee**—commercial model depends on how you package and monetize workforce features for your customers . **Fully embedded** gives you complete control over the worker experience via API . Best for platforms wanting global payroll with no API surcharges.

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
