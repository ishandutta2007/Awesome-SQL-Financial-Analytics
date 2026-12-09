# Awesome-SQL-Financial-Analytics

# Top SQL Financial Analytics Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on SQL-First Financial Reporting, SaaS Revenue & Cohort Analytics, BI-as-Code, Financial Modeling Workbooks & Accounting Data Warehouses*  
**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **SQL Financial Analytics**. These tools enable finance teams, FP&A analysts, and data engineers to query transactional payment, billing, and general ledger databases using SQL to calculate MRR/ARR, net dollar retention, cohort churn, unit economics, gross margins, and audit-ready financial statements.

**Examples** include Stripe Sigma, Metabase, Mode, Sigma Computing, Hex, Looker, Tableau, Power BI, Chartio, and Redash (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for SQL-first BI platforms, BI-as-Code frameworks, dbt financial/SaaS metric packages, high-speed analytical SQL engines, relational financial spreadsheets, and open-source accounting data pipelines — ideal for FP&A engineers, financial data analysts, and CFO data teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Sigma](https://stripe.com)**  
  Built-in interactive SQL analytics environment inside Stripe enabling finance and data teams to query live payments, subscriptions, payouts, and dispute tables with pre-built financial templates.

- **[Metabase Cloud](https://metabase.com)**  
  Hosted business intelligence platform combining a visual query builder with a full SQL editor, interactive financial dashboards, scheduled executive pulses, and white-label embedding.

- **[Mode (by ThoughtSpot)](https://mode.com)**  
  Collaborative analytics workspace uniting a fast SQL editor, integrated Python/R notebooks, and custom visual dashboards for deep cohort and revenue modeling.

- **[Sigma Computing](https://sigmacomputing.com)**  
  Cloud analytics and BI platform offering a familiar spreadsheet interface backed by live SQL pushdown to cloud data warehouses—widely adopted by FP&A teams.

- **[Hex](https://hex.tech)**  
  Collaborative data workspace combining polyglot SQL and Python notebooks with interactive, publishable financial models and executive data apps.

- **[Google Looker](https://google.com)**  
  Enterprise business intelligence and semantic modeling platform powered by LookML for governed SQL revenue definitions, cohort analysis, and board reporting.

- **[Tableau Cloud](https://tableau.com)**  
  Industry-standard visual analytics and BI platform enabling interactive drag-and-drop financial exploration, custom SQL queries, and executive scorecards.

- **[Microsoft Power BI](https://microsoft.com)**  
  Enterprise business analytics suite integrating SQL queries, DAX financial modeling, Power Query ETL, and executive financial dashboards.

- **[Chartio (Acquired by Atlassian)](https://atlassian.com)**  
  Pioneering cloud SQL visual query builder and dashboarding platform that popularized interactive visual-to-SQL exploration for business and finance teams.

- **[Redash (Hosted / Databricks SQL)](https://redash.io)**  
  Developer-loved SQL query and dashboarding platform designed for rapid financial reporting, scheduled query alerts, and API-driven metric sharing.

## Open-Source GitHub Projects

- **[Apache Superset](https://github.com)**  
  Enterprise-ready open-source data exploration and visualization platform featuring SQL Lab, cohort/funnel charts, caching, fine-grained RBAC, and embedded analytics.

- **[Metabase](https://github.com)**  
  Leading open-source SQL BI tool allowing finance and operations teams to query transactional databases, build MRR/churn dashboards, and automate Slack/email reports.

- **[Redash](https://github.com)**  
  Classic open-source SQL query editor and dashboarding tool supporting dozens of databases, parameterized financial reports, scheduled refreshes, and threshold alerts.

- **[Evidence](https://github.com)**  
  Code-driven open-source BI framework combining SQL and Markdown to publish clean, version-controlled monthly board packs, P&L narratives, and investor updates.

- **[Lightdash](https://github.com)**  
  Open-source Looker alternative built for dbt that turns governed dbt SQL models and financial metrics into self-service dashboards.

- **[Rill Data](https://github.com)**  
  Ultra-fast open-source BI-as-Code platform powered by embedded DuckDB and ClickHouse for sub-second slice-and-dice revenue, margin, and transaction exploration.

- **[dbt Core](https://github.com)**  
  Industry-standard analytics engineering framework enabling modular, version-controlled SQL financial transformations, automated reconciliation tests, and audit lineage.

- **[dbt-stripe / dbt-quickbooks / Fivetran dbt Packages](https://github.com)**  
  Open-source dbt SQL modeling packages that transform raw Stripe, QuickBooks, NetSuite, and Zuora tables into standardized MRR, ARR, churn, and cash-flow marts.

- **[Cube](https://github.com)**  
  Open-source universal semantic layer and metrics API ensuring consistent SQL definitions for ARR, Gross Margin, CAC, and LTV across all BI frontends.

- **[DuckDB](https://github.com)**  
  Ultra-fast in-process analytical SQL database widely used by financial analysts to run complex window functions, `ASOF` joins, and Parquet ledger queries locally.

- **[ClickHouse](https://github.com)**  
  Blazing-fast open-source columnar OLAP database engineered for real-time SQL aggregation across billions of payment events, ledger entries, and tick records.

- **[Grist](https://github.com)**  
  Modern open-source relational spreadsheet combining SQL-like relational structure with native Python formulas—ideal for Sigma-style FP&A models and budget-vs-actuals.

- **[Marimo](https://github.com)**  
  Next-generation reactive open-source Python and SQL notebook that automatically updates dependent financial projections and deploys as interactive web apps.

- **[JupyterLab (with JupySQL)](https://github.com)**  
  Foundational open-source interactive computing environment paired with JupySQL and Plotly to combine SQL warehouse queries with Python financial modeling.

- **[Airbyte](https://github.com)**  
  Open-source ELT data integration platform with connectors for syncing Stripe, QuickBooks, Xero, NetSuite, Chargebee, and bank feeds into a central SQL warehouse.

- **[dlt (data load tool)](https://github.com)**  
  Lightweight open-source Python library for building declarative ELT pipelines that load payment, billing, and accounting APIs into SQL databases cleanly.

- **[DataEase](https://github.com)**  
  Open-source, drag-and-drop business intelligence and data visualization platform enabling rapid creation of interactive financial KPI dashboards.

- **[Perspective (FINOS)](https://github.com)**  
  High-performance, WebAssembly-powered interactive analytics and data visualization component built in fintech for pivoting large financial SQL/Arrow datasets in the browser.

- **[Bigcapital](https://github.com)**  
  Modern open-source double-entry accounting platform backed by a clean relational SQL schema for querying real-time P&L, balance sheets, and cash flows.

- **[ERPNext (Frappe Accounting)](https://github.com)**  
  Comprehensive open-source ERP storing double-entry general ledgers, invoices, budgets, and cost centers in MariaDB/PostgreSQL for direct SQL financial reporting.

### Additional Strong Open-Source Options

- **[Shaper](https://github.com)** for a minimalist, DuckDB-powered open-source BI dashboarding tool built around pure SQL queries.
- **[Visivo](https://github.com)** for a Git-native BI-as-Code framework defining SQL queries, financial charts, and dashboards declaratively in YAML.
- **[NocoDB](https://github.com)** for turning existing SQL databases into collaborative spreadsheet, Kanban, and chart views for finance operations teams.
- **[Great Expectations](https://github.com)** for automated SQL data quality checks validating ledger balance integrity (`debits == credits`) and revenue completeness.
- **[Hummingbot / Quantitative Finance SQL Toolkits (`gs-quant` / `ffn`)](https://github.com)** for open-source Python financial analysis libraries paired with SQL databases for risk, return, and portfolio analytics.

**Frameworks for building custom systems**: Combine **Airbyte + dlt** (Stripe/ERP/accounting ingestion), **dbt Core + dbt_stripe** (reconciled MRR/ARR & general ledger SQL marts), **DuckDB** or **ClickHouse** (high-speed analytical SQL compute), **Cube** (governed financial metrics layer), and **Apache Superset**, **Metabase**, or **Evidence** (interactive dashboards & board-ready Markdown+SQL reports) for a complete open-source SQL Financial Analytics stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer
