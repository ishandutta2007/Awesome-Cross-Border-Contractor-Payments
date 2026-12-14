<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cross-Border Contractor Payments Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/>
  <img src="https://img.shields.io/badge/Last%20Updated-December%202026-blue?style=flat-square" alt="Last Updated"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌍 Awesome Cross-Border Contractor Payments

> **Curated List of SaaS Platforms & Open-Source GitHub Projects for Global Contractor Onboarding, Multi-Currency Mass Payouts, W-8BEN / W-9 & 1099-NEC Tax Compliance, Contractor Invoicing, and FX Settlement.**

This repository tracks the leading **SaaS platforms** and **open-source projects** for **Cross-Border Contractor Payments** and **global workforce payouts**. These tools help finance, HR, and engineering teams onboard international freelancers and independent contractors across 150+ countries, generate compliant localized agreements, collect tax forms (W-8BEN, W-8BEN-E, W-9, 1099-NEC), automate invoice approvals, and disburse multi-currency payouts via SWIFT, SEPA, ACH, local bank rails, and stablecoins.

**Open-source emphasis**: Dedicated open-source global-treasury-only platforms are uncommon due to banking, money-transmitter, and FX licensing regulations; therefore, the open-source section highlights multi-currency payout & ledger engines (`Formance Ledger`, `Mojaloop`, `Apache Fineract`, `TigerBeetle`), payment orchestration (`Hyperswitch`), workflow automation (`n8n`), contractor invoicing & ERP portals (`ERPNext`, `Odoo`, `Invoice Ninja`, `Akaunting`), and compliance/BI tooling (`Docassemble`, `Budibase`, `Paperless-ngx`, `Apache Superset`, `Metabase`) needed to build sovereign cross-border contractor payout stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [💼 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [☕ Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

Global cross-border B2B and contractor payments represent a multi-trillion-dollar annual payment volume, with the dedicated global payroll, Employer of Record (EOR), and contractor management SaaS segment estimated at **$15B+ annually** and growing rapidly alongside remote-first hiring. The sector is **moderately fragmented**: a handful of well-funded leaders (such as Deel, Wise, Gusto, Tipalti, and Remote) capture significant mid-market and enterprise share, while dozens of regional, vertical, and stablecoin-rail challengers compete on local payout corridors and FX pricing.

---

## 💼 SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Deel](https://deel.com)** | Global payroll and contractor management platform automating localized compliance contracts, W-8/W-9 tax collection, and instant multi-currency payouts across 150+ countries. | **$49/contractor/mo** (Contractor Management); $325/hire/mo (COR) | No time-locked free trial; free basic HRIS module for small teams/startups & live demo | **~$17.3B** valuation ($1.4B+ ARR) |
| **[Wise Business](https://wise.com)** | International business banking and batch payout API offering real mid-market FX rates, local multi-currency account details, and mass contractor disbursements. | **$0/mo** subscription; pay-as-you-go mid-market FX + variable transfer fee | **Free forever** account ($0/mo); free to hold balances & receive local transfers; no minimum balance | **~$11B** market cap (~$2.5B net revenue) |
| **[Gusto International Contractor Payments](https://gusto.com)** | Unified US payroll and international contractor payout solution enabling companies to pay global contractors in 120+ countries with automated exchange rates and tax reporting. | **$49/mo** base + **$6/person/mo** (Solo/Simple); $0/mo extra per int'l contractor (FX/tx fees apply) | No free trial for core payroll; free account setup & team exploration until first payroll run | **~$9.5B** valuation ($1B+ TTM revenue) |
| **[Tipalti](https://tipalti.com)** | Enterprise global payables and mass-payout automation platform featuring self-service supplier/contractor onboarding, KPMG-vetted tax compliance, and 196-country payouts. | **$99/mo** (AP Automation) or **$249/mo** (Mass Payments) + per-tx & FX fees | No free tier or self-serve free trial; live sales demo & scoped pilot only | **~$8.3B** valuation ($200M+ ARR) |
| **[Papaya Global](https://papayaglobal.com)** | Enterprise global workforce payments and payroll platform powered by licensed payment rails for compliant cross-border contractor and employee disbursements. | **$3.50/user/mo** (Payments OS) or **$5/contractor/mo** (Contractor Management); $199/mo (COR) | No free tier or free trial; guided platform demo only | **~$3.7B** valuation (~$440M funding) |
| **[Remote](https://remote.com)** | Global HR and international contractor payment platform offering compliant country-specific agreements, automated contractor invoicing, and zero-markup FX payouts. | **$29/active contractor/mo** (Standard); $99/mo (Plus); $325/mo (COR) | **30-day free trial** for Contractor Management (full access upon inviting first contractor) | **~$3B** valuation ($300M+ ARR) |
| **[Payoneer](https://payoneer.com)** | Cross-border B2B payment and marketplace mass-payout network enabling businesses to disburse funds globally to contractors in local currencies. | **$0/mo** subscription; 1%–4% FX conversion, $1.50 same-currency withdrawal | **Free forever** account ($0/mo); $29.95 annual fee waived when receiving ≥$6,000 over 12 months | **~$2.5B** market cap (~$1.08B TTM revenue) |
| **[Oyster](https://oysterhr.com)** | Distributed workforce employment and global contractor platform simplifying cross-border compliance, multi-currency invoice approvals, and localized contracts. | **$29/contractor/mo** (Contractor Management); $699/employee/mo (EOR) | **30-day free trial** for Global Contractor management (full access for onboarding & invoicing) | **~$1.2B** valuation (~$96.6M est. revenue) |
| **[Multiplier](https://usemultiplier.com)** | Global employment and freelance payment platform offering automated multi-currency contractor payouts, IP protection clauses, and local labor compliance. | **$40/contractor/mo** (billed annually); $400/contractor/mo (COR) | No free tier or self-serve free trial; live product demo with sales specialist only | **~$400M** est. valuation ($180M+ est. ARR) |
| **[Plane (formerly Pilot.co)](https://plane.com)** | Global payroll, contractor payment, and HR platform built for remote teams hiring international contractors with automated tax forms and flat-fee FX transfers. | **$39/active contractor/mo** ($0 for inactive months); $19/mo (US employees) | **Free forever** core HRIS ($0/person); no self-serve payroll trial (interactive sandbox & demo) | **Undisclosed** (VC-backed by YC, Innovation Nest) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending). Click any Stars_Badge to view the repository's stargazers.

- **[n8n](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Source-available workflow automation platform ideal for orchestrating automated contractor onboarding, W-8/W-9 reminders, invoice approvals, and Wise/Stripe Connect batch payouts.

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Enterprise-grade open-source BI and data visualization platform for tracking global contractor spend by country, FX spread costs, and 1099/withholding thresholds.

- **[Odoo (Accounting, Expenses & Batch Payments)](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Modular open-source business suite offering multi-currency vendor bill approvals, automated FX gain/loss journals, and ISO 20022 / SEPA XML batch payout generation.

- **[Metabase](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  Fast, open-source analytics and SQL dashboarding tool for monitoring cross-border contractor payout volumes, currency exposure, and departmental budgets.

- **[Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx)** [![GitHub_Stars](https://img.shields.io/github/stars/paperless-ngx/paperless-ngx?style=social&color=white)](https://github.com/paperless-ngx/paperless-ngx/stargazers)  
  Community-maintained document management system for OCR indexing and archiving signed contractor MSAs, W-8BEN/W-9 tax forms, and foreign tax residency certificates.

- **[Hyperswitch (Juspay)](https://github.com/juspay/hyperswitch)** [![GitHub_Stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white)](https://github.com/juspay/hyperswitch/stargazers)  
  High-performance open-source payment switch and orchestration engine supporting multi-processor routing, global payout rails, and unified settlement reconciliation.

- **[ERPNext (Frappe HR, Buying & Multi-Currency Accounting)](https://github.com/frappe/erpnext)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Full-featured open-source ERP supporting international contractor supplier profiles, multi-currency purchase invoices, withholding tax (TDS/1099), and batch payment orders.

- **[Budibase](https://github.com/Budibase/budibase)** [![GitHub_Stars](https://img.shields.io/github/stars/Budibase/budibase?style=social&color=white)](https://github.com/Budibase/budibase/stargazers)  
  Open-source low-code platform for building custom internal contractor portals, invoice submission workflows, and IBAN/SWIFT validation dashboards.

- **[TigerBeetle](https://github.com/tigerbeetle/tigerbeetle)** [![GitHub_Stars](https://img.shields.io/github/stars/tigerbeetle/tigerbeetle?style=social&color=white)](https://github.com/tigerbeetle/tigerbeetle/stargazers)  
  High-performance, mission-critical distributed financial accounting database built for double-entry ledger clearing and high-volume mass payout settlement.

- **[Invoice Ninja](https://github.com/invoiceninja/invoiceninja)** [![GitHub_Stars](https://img.shields.io/github/stars/invoiceninja/invoiceninja?style=social&color=white)](https://github.com/invoiceninja/invoiceninja/stargazers)  
  Open-source invoicing, time-tracking, and client/vendor portal platform supporting multi-currency contractor billing, recurring retainers, and payment gateway integrations.

- **[Akaunting](https://github.com/akaunting/akaunting)** [![GitHub_Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white)](https://github.com/akaunting/akaunting/stargazers)  
  Free, open-source online accounting software featuring multi-currency vendor bills, live exchange-rate tracking, contractor payment scheduling, and expense reports.

- **[Beancount](https://github.com/beancount/beancount)** [![GitHub_Stars](https://img.shields.io/github/stars/beancount/beancount?style=social&color=white)](https://github.com/beancount/beancount/stargazers)  
  Plain-text, double-entry accounting system ideal for Git-versioned multi-currency contractor ledgers with exact FX cost-basis tracking.

- **[Kill Bill](https://github.com/killbill/killbill)** [![GitHub_Stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers)  
  Open-source subscription billing and payments platform with multi-currency invoicing, automated retries, and extensible payment gateway plugins.

- **[hledger](https://github.com/simonmichael/hledger)** [![GitHub_Stars](https://img.shields.io/github/stars/simonmichael/hledger?style=social&color=white)](https://github.com/simonmichael/hledger/stargazers)  
  Cross-platform plain-text accounting tool for tracking multi-currency contractor payouts, FX conversions, and tax-deductible expenses.

- **[Apache Fineract](https://github.com/apache/fineract)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/fineract?style=social&color=white)](https://github.com/apache/fineract/stargazers)  
  Mature open-source core banking and financial ledger platform supporting multi-currency accounts, automated fee schedules, and cross-border payment orchestration.

- **[Formance Ledger](https://github.com/formancehq/ledger)** [![GitHub_Stars](https://img.shields.io/github/stars/formancehq/ledger?style=social&color=white)](https://github.com/formancehq/ledger/stargazers)  
  Open-source programmable financial ledger engineered for orchestrating multi-currency contractor wallets, escrow holds, FX conversions, and automated payout splits.

- **[Docassemble](https://github.com/jhpyle/docassemble)** [![GitHub_Stars](https://img.shields.io/github/stars/jhpyle/docassemble?style=social&color=white)](https://github.com/jhpyle/docassemble/stargazers)  
  Open-source expert system for guided interviews and document assembly—ideal for generating localized contractor agreements, MSAs, and W-8BEN/W-9 tax forms.

- **[Mojaloop](https://github.com/mojaloop/mojaloop)** [![GitHub_Stars](https://img.shields.io/github/stars/mojaloop/mojaloop?style=social&color=white)](https://github.com/mojaloop/mojaloop/stargazers)  
  Open-source real-time interoperable payment switch designed for instant, low-cost cross-border and domestic clearing across financial institutions and mobile money wallets.

**Frameworks for building custom systems**: Combine **Docassemble** (localized contracts & W-8/W-9 collection), **Budibase** (contractor portal & IBAN/SWIFT validation), **ERPNext / Odoo** (multi-currency AP & ISO 20022 batch files), **Formance Ledger** (wallet & FX accounting), and **n8n + Wise API** (automated payout execution) for a transparent, sovereign Cross-Border Contractor Payments stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Cross-border contractor payments are subject to strict tax, labor, and financial regulations—including worker misclassification laws, US IRS Form W-8BEN/W-9 & 1099-NEC reporting, cross-border withholding taxes (such as Indian TDS under Section 195), and OFAC/AML sanctions screening; always consult qualified international tax and employment counsel.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cross-Border-Contractor-Payments&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cross-Border-Contractor-Payments&type=date&legend=top-left)

---

## ☕ Support

Thank you for exploring **Awesome Cross-Border Contractor Payments**! 🙏  
If you found this resource helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your finance, HR, or engineering team

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=github-sponsors" alt="Sponsor on GitHub"/></a>
