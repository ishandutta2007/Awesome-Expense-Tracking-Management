# Awesome-Expense-Tracking-Management

## Top Expense Tracking & Management Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Corporate Spend & Employee Reimbursement, Receipt OCR & Line-Item Extraction, Multi-Level Expense Approvals, Accounting & ERP Sync, Budgeting & Double-Entry Expense Ledgers*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Expense Tracking & Management**. These platforms, receipt-scanning pipelines, and financial ledgers streamline employee out-of-pocket reimbursements, corporate card reconciliation, per-diem and mileage tracking, multi-tier manager approval workflows, GST/VAT tax categorization, and automated General Ledger journal posting.



**Examples** include Xero Expenses, Expensify, Ramp, Brex, Divvy (BILL Spend & Expense), Airbase (Paylocity), Zoho Expense, Pleo, Spendesk, and FreshBooks (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-stack open-source employee expense & ERP suites (ERPNext Expenses, Odoo Expenses, Frappe HR, Dolibarr), dedicated accounting & expense trackers (Akaunting, Bigcapital, Actual Budget, Firefly III, Crater, Invoice Ninja), receipt OCR & document archiving engines (Paperless-ngx, Docling, PaddleOCR), and open-banking/ledger backends (Formance Ledger, TigerBeetle) — ideal for finance controllers, FinOps/Ops leads, SMB founders, and fintech developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Ramp](https://ramp.com)** | Finance automation platform uniting smart corporate cards, automated receipt matching via SMS/email, real-time policy enforcement, bill pay, and AI-powered accounting coding. | Free plan ($0/user/mo); Ramp Plus starts at $15/user/mo ($12/user/mo billed annually) + platform fee. | **Free forever plan:** $0/mo, unlimited physical & virtual cards, basic receipt matching, bill pay, and QuickBooks/Xero sync. | ~$78B valuation ($2B+ ARR) |
| **[Xero Expenses](https://xero.com)** | Cloud expense claim and receipt-capture add-in integrated natively with Xero Accounting featuring mobile OCR scanning, mileage tracking, multi-currency claims, and real-time spend analytics. | Starts at $15/mo (Early/Ignite); Xero Expenses included in Established ($80/mo) or $4/active user/mo add-on. | **30-day free trial:** Full sandbox access for 30 days; converts to read-only afterward (no permanent free tier). | ~$14B market cap (~$1.7B annual revenue) |
| **[Zoho Expense](https://zoho.com)** | End-to-end travel and expense management SaaS offering auto-scan receipt OCR, mileage/per-diem tracking, multi-stage approval hierarchies, and tight Zoho Books/ERP integration. | Starts at $3/active user/mo (Essentials, billed annually, 5-user min); Standard $4/user/mo; Premium $7/user/mo. | **Free forever plan:** Up to 3 users, 20 AI receipt autoscans/user/mo, 5 GB receipt storage; no corporate card feeds or multi-level approvals. | ~$12.5B est. valuation (~$1.5B annual revenue) |
| **[Airbase (by Paylocity)](https://airbase.com)** | Comprehensive spend management suite uniting Accounts Payable automation, corporate cards, employee expense reimbursements, and guided procurement workflows. | Paylocity base starts around $5/employee/mo; Airbase spend management priced via custom quote. | **Demo-only evaluation:** No self-serve free tier or public free trial; requires guided sales demo. | ~$9.3B market cap (Paylocity, ~$1.77B annual revenue) |
| **[BILL Spend & Expense (formerly Divvy)](https://bill.com)** | Proactive budget-enforced spend management platform pairing virtual/physical corporate cards with real-time departmental budget controls and automated expense categorization. | $0/mo software fee (monetized via card interchange fees). | **Free forever plan:** $0/mo, unlimited virtual/physical cards, real-time budgets, receipt capture, and QuickBooks/Xero/NetSuite sync. | ~$5.3B market cap (BILL Holdings, ~$1.65B annual revenue) |
| **[Brex](https://brex.com)** | Enterprise spend management platform combining global corporate cards, automated expense compliance, travel booking, procurement workflows, and multi-entity ERP integrations. | Essentials $0/mo; Premium starts at $12/user/mo; Enterprise custom. | **Free forever plan (Essentials):** $0/mo, global cards, 1 local card program, up to 2 entities, bill pay, and basic accounting integrations. | $5.15B acquisition valuation (Capital One, $1B+ ARR) |
| **[Pleo](https://pleo.io)** | European business spending platform providing smart company cards, out-of-pocket reimbursement tracking, automated VAT receipt collection, and direct accounting exports. | Starts at £8/user/mo (Start plan, max 1 admin); Build £14/user/mo (3-user min); Optimise £18/user/mo. | **14–21 day free trial:** Full feature evaluation for 14–21 days; Start plan capped at 1 vendor card and £5,000 credit limit. | $4.7B peak valuation (~$110M–$150M+ ARR) |
| **[Spendesk](https://spendesk.com)** | All-in-one spend management solution combining virtual cards, invoice approvals, employee expense claims, budget ownership, and pre-accounting reconciliation. | Modular base platform fee (typically starting around €200–€350/mo) + per-user/add-on fees. | **Demo-only evaluation:** No permanent free tier or self-serve free trial; requires custom sales demo. | ~$1.14B valuation (~$50M–$110M+ ARR) |
| **[FreshBooks](https://freshbooks.com)** | Cloud accounting and expense tracking platform tailored for small businesses and agencies featuring mobile receipt scanning, project expense bill-back, and tax-ready reporting. | Starts at $23/mo (Lite); Plus $43/mo; Premium $70/mo (+$11/mo per extra user). | **30-day free trial:** No credit card required for 30 days; Lite plan capped at 5 billable clients (no permanent free tier). | $1B+ valuation (~$75M–$80M ARR) |
| **[Expensify](https://expensify.com)** | Global expense management and corporate card platform powered by SmartScan OCR automating receipt transcription, multi-level approval policies, per-diem rules, and ERP/accounting sync. | Starts at $5/user/mo (Collect, billed annually); Control $9–$36/user/mo. | **Free forever plan (Individuals):** $0/mo, unlimited SmartScans, mileage tracking, and CSV export; no team workspace or ERP sync. | ~$130M market cap (~$175M annual revenue) |



## Open-Source GitHub Projects



- **[ERPNext & Frappe HR (`frappe/hrms` & `frappe/erpnext` - Expense Claims & Accounting)](https://github.com)**  

  Flagship open-source enterprise expense management and ERP suite offering employee expense claims, advance requests, receipt attachments, multi-level manager approvals, cost-center budgets, and direct General Ledger posting.



- **[Odoo Community Edition (`odoo/odoo` - Expenses, Fleet & Accounting)](https://github.com)**  

  Modular open-source business suite uniting mobile/email receipt submission, manager approval workflows, mileage/fleet tracking, customer re-invoicing, and double-entry accounting reconciliation.



- **[Akaunting (`akaunting/akaunting`)](https://github.com)**  

  Modern, self-hosted open-source accounting and expense management software built with Laravel and Vue.js featuring vendor bills, expense categorization, multi-currency tracking, and cash-flow reports.



- **[Firefly III (`firefly-iii/firefly-iii`)](https://github.com)**  

  Battle-tested, feature-rich self-hosted open-source financial and expense manager built with PHP/Laravel supporting double-entry bookkeeping, strict rule-based auto-categorization, budgets, and CSV/bank imports.



- **[Actual Budget (`actualbudget/actual`)](https://github.com)**  

  Local-first, privacy-focused open-source envelope budgeting and expense tracking engine written in TypeScript offering instant multi-account reconciliation, scheduled expenses, and custom reports.



- **[Bigcapital (`bigcapitalhq/bigcapital`)](https://github.com)**  

  Fast, modern open-source financial accounting and expense platform built with TypeScript, Node.js, and React providing double-entry ledgers, receipt attachments, and real-time P&L tracking.



- **[Invoice Ninja (`invoiceninja/invoiceninja`) & Crater (`crater-invoice/crater`)](https://github.com)**  

  Popular open-source invoicing and expense-tracking platforms enabling teams and agencies to log billable project expenses, attach vendor receipts, and convert expenses directly into client invoices.



- **[Dolibarr ERP & CRM (`Dolibarr/dolibarr` - Expense Reports & Trips)](https://github.com)**  

  Lightweight, modular open-source ERP suite including a dedicated Expense Reports & Mileage module with tax rates, approval workflows, and direct bank payment reconciliation.



- **[Kimai (`kimai/kimai`)](https://github.com)**  

  Popular open-source time and project expense tracking platform featuring expense plugins, per-project budget caps, multi-currency rates, and client billing exports.



- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com)**  

  Leading self-hosted document management system that watches email/mobile receipt uploads, runs Tesseract OCR, auto-tags vendors and expense categories via ML, and archives tax-compliant receipts.



- **[Docling (IBM Research `docling-project/docling`) & PaddleOCR (`PaddlePaddle/PaddleOCR`)](https://github.com)**  

  State-of-the-art open-source AI document and receipt OCR engines extracting merchant names, dates, tax amounts, and itemized line tables from crumpled receipts and PDF invoices.



- **[Grist (`gristlabs/grist-core`) & NocoDB (`nocodb/nocodb`)](https://github.com)**  

  Modern open-source relational spreadsheet-database hybrids widely used by finance ops teams to build custom departmental spend trackers, approval queues, and per-diem calculators.



- **[BudgetBee / Wallos (`ellite/Wallos`)](https://github.com)**  

  Clean, self-hosted open-source SaaS subscription and recurring vendor spend tracker helping IT and finance teams monitor renewals, seat costs, and multi-currency software expenses.



- **[hledger (`simonmichael/hledger`) & Beancount (`beancount/beancount`)](https://github.com)**  

  Auditable, Git-friendly open-source Plain Text Accounting engines offering CLI and web UIs (`Fava`) for tracking multi-currency expenses, reimbursements, and tax-ready ledger reports.



- **[Formance Ledger (`formancehq/ledger`) & Blnk (`jerry-enebeli/blnk`)](https://github.com)**  

  Modern open-source programmable double-entry financial ledger backends written in Go—ideal for fintech teams building custom corporate card authorization, virtual wallets, and spend limits.



- **[Plaid-style Open Banking Sync (`nordigen` / GoCardless & `actualbudget/actual-server`)](https://github.com)**  

  Open-source bank-feed connectors and OFX/CAMT.053 parsers automatically importing corporate bank and credit card statement transactions for zero-touch reconciliation.



- **[Budibase (`Budibase/budibase`) & Appsmith (`appsmithorg/appsmith`)](https://github.com)**  

  Leading open-source low-code internal app builders enabling finance teams to launch custom mobile receipt-capture portals and multi-step reimbursement approval apps over PostgreSQL.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Self-hostable workflow automation engine connecting incoming receipt emails/Slack uploads to AI OCR extraction (`Docling`/Vision LLMs), policy checks, manager approval buttons, and ERP journal posting.



- **[Documenso (`documenso/documenso`)](https://github.com)**  

  Self-hosted open-source electronic signature platform used to collect auditable employee corporate-card policy acknowledgments and vendor payment authorizations.



- **[Metabase (`metabase/metabase`) & Apache Superset (`apache/superset`)](https://github.com)**
