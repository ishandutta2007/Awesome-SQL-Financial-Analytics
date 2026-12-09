# Awesome-SQL-Financial-Analytics

![Awesome SQL Financial Analytics Banner](assets/banner.svg)

<!-- Badges -->
<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome">
    <img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/>
  </a>
  <a href="https://discord.gg/jc4xtF58Ve">
    <img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
  </a>
  <a href="https://github.com/ishandutta2007">
    <img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" />
  </a>
</p>

## 🏆 Top SQL Financial Analytics Ecosystem


**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  

*Focused on SQL-First Financial Reporting, SaaS Revenue & Cohort Analytics, BI-as-Code, Financial Modeling Workbooks & Accounting Data Warehouses*  

**Last updated: December 2026**

---

## 📊 Sector Overview & Market Dynamics

The **SQL-First Financial Analytics** market is estimated at **$12–18B** (2024), spanning embedded analytics, BI platforms, semantic layers, and financial data pipelines. The sector is **moderately concentrated** at the enterprise tier (Looker, Tableau, Power BI dominate ~55% of Fortune 500 deployments) but **highly fragmented** in the mid-market and modern data stack, where 15+ vendors compete on semantic modeling (Cube, dbt), BI-as-Code (Evidence, Lightdash), and streaming OLAP (ClickHouse, Apache Doris). No single winner-take-all dynamic exists; instead, best-of-breed composable stacks prevail.

---

## ☁️ SaaS/Hosted Platforms

| Product | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) | Description |
|---------|------------------------|--------------------------|-----------------------------------|-------------|
| **Microsoft Power BI** 🏢 | **$10/user/mo** (Pro); $20/user/mo (Premium Per User) | **Free Desktop** (local only, no sharing); 60-day Pro trial | **$211.9B** revenue (Microsoft FY2024) | Enterprise business analytics suite integrating SQL queries, DAX financial modeling, Power Query ETL, and executive financial dashboards. |
| **Google Looker** 🔍 | **$5,000/mo** (standard edition, ~15 users); custom enterprise | **30-day free trial** (full platform, up to 10 users) | **$305.6B** revenue (Alphabet FY2024); Looker acquired $2.6B (2019) | Enterprise business intelligence and semantic modeling platform powered by LookML for governed SQL revenue definitions, cohort analysis, and board reporting. |
| **Tableau Cloud** 📈 | **$75/user/mo** (Creator); $40 (Explorer); $15 (Viewer) | **14-day free trial** (full Creator features) | **$34.9B** revenue (Salesforce FY2024); Tableau acquired $15.7B (2019) | Industry-standard visual analytics and BI platform enabling interactive drag-and-drop financial exploration, custom SQL queries, and executive scorecards. |
| **Stripe Sigma** 💳 | **$0.03/query** + $15/mo base; volume discounts | **Free tier: 5 queries/mo** on Stripe data (forever) | **$14.4B** revenue (Stripe FY2023); **$65B** valuation (2024) | Built-in interactive SQL analytics environment inside Stripe enabling finance and data teams to query live payments, subscriptions, payouts, and dispute tables with pre-built financial templates. |
| **Mode (by ThoughtSpot)** 🤝 | **$500/mo** (Team, 5 editors); $2,000/mo (Business, 20 editors) | **14-day free trial** (full Business plan); **Free forever**: 1 editor, 5 viewers | **$500M+** revenue (ThoughtSpot FY2024); **$4.2B** valuation (2024) | Collaborative analytics workspace uniting a fast SQL editor, integrated Python/R notebooks, and custom visual dashboards for deep cohort and revenue modeling. |
| **Sigma Computing** 📊 | **$3,000/mo** (Team, 10 users); custom enterprise | **14-day free trial** (full platform); **Free tier**: 1 user, read-only (limited) | **$100M+** ARR (2024); **$1.5B** valuation (2023) | Cloud analytics and BI platform offering a familiar spreadsheet interface backed by live SQL pushdown to cloud data warehouses—widely adopted by FP&A teams. |
| **Hex** 🧙 | **$360/mo** (Team, 3 editors); $1,200/mo (Business, 10 editors) | **14-day free trial** (full Business); **Free forever**: 1 editor, unlimited viewers | **$50M+** ARR (2024); **$520M** valuation (2023) | Collaborative data workspace combining polyglot SQL and Python notebooks with interactive, publishable financial models and executive data apps. |
| **Metabase Cloud** 📋 | **$85/mo** (Starter, 5 users); $250/mo (Pro, 10 users); $500/mo (Enterprise) | **14-day free trial** (Pro); **Free forever**: Self-hosted OSS only (Cloud has no free tier) | **$50M+** ARR (2024); **$200M+** valuation (2021) | Hosted business intelligence platform combining a visual query builder with a full SQL editor, interactive financial dashboards, scheduled executive pulses, and white-label embedding. |
| **Redash (Hosted / Databricks SQL)** 🔴 | **$49/user/mo** (Standard); custom enterprise | **14-day free trial**; **Free tier**: Self-hosted OSS only | **$1.6B** valuation (Databricks acquisition 2020); Databricks **$43B** valuation (2024) | Developer-loved SQL query and dashboarding platform designed for rapid financial reporting, scheduled query alerts, and API-driven metric sharing. |
| **Chartio (Acquired by Atlassian)** 📉 | **Discontinued** (sunset Feb 2022) | **N/A** — product retired | **$3.8B** revenue (Atlassian FY2024); Chartio acquired ~$30M (2021) | Pioneering cloud SQL visual query builder and dashboarding platform that popularized interactive visual-to-SQL exploration for business and finance teams. |

> **Note on Pricing**: Prices reflect 2024 public list pricing for USD. Enterprise tiers are typically custom. "Free Tier" column specifies the perpetual free plan limits; where only a trial exists, trial duration and limits are noted. Company size uses latest public revenue (for public cos) or valuation (for private cos).

---

## 🌟 Open-Source GitHub Projects

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| [![Apache Superset Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers) **[Apache Superset**](https://github.com/apache/superset) | **75,849** | Enterprise-ready open-source data exploration and visualization platform featuring SQL Lab, cohort/funnel charts, caching, fine-grained RBAC, and embedded analytics. |
| [![NocoDB Stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social&color=white)](https://github.com/nocodb/nocodb/stargazers) **[NocoDB**](https://github.com/nocodb/nocodb) | **65,706** | Turn existing SQL databases into collaborative spreadsheet, Kanban, and chart views for finance operations teams. |
| [![ClickHouse Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers) **[ClickHouse**](https://github.com/ClickHouse/ClickHouse) | **51,478** | Blazing-fast open-source columnar OLAP database engineered for real-time SQL aggregation across billions of payment events, ledger entries, and tick records. |
| [![Metabase Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers) **[Metabase**](https://github.com/metabase/metabase) | **50,862** | Leading open-source SQL BI tool allowing finance and operations teams to query transactional databases, build MRR/churn dashboards, and automate Slack/email reports. |
| [![DuckDB Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers) **[DuckDB**](https://github.com/duckdb/duckdb) | **43,891** | Ultra-fast in-process analytical SQL database widely used by financial analysts to run complex window functions, `ASOF` joins, and Parquet ledger queries locally. |
| [![ERPNext Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers) **[ERPNext (Frappe Accounting)**](https://github.com/frappe/erpnext) | **42,004** | Comprehensive open-source ERP storing double-entry general ledgers, invoices, budgets, and cost centers in MariaDB/PostgreSQL for direct SQL financial reporting. |
| [![DataEase Stars](https://img.shields.io/github/stars/dataease/dataease?style=social&color=white)](https://github.com/dataease/dataease/stargazers) **[DataEase**](https://github.com/dataease/dataease) | **24,771** | Open-source, drag-and-drop business intelligence and data visualization platform enabling rapid creation of interactive financial KPI dashboards. |
| [![Marimo Stars](https://img.shields.io/github/stars/marimo-team/marimo?style=social&color=white)](https://github.com/marimo-team/marimo/stargazers) **[Marimo**](https://github.com/marimo-team/marimo) | **23,989** | Next-generation reactive open-source Python and SQL notebook that automatically updates dependent financial projections and deploys as interactive web apps. |
| [![Airbyte Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers) **[Airbyte**](https://github.com/airbytehq/airbyte) | **22,496** | Open-source ELT data integration platform with connectors for syncing Stripe, QuickBooks, Xero, NetSuite, Chargebee, and bank feeds into a central SQL warehouse. |
| [![Cube Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers) **[Cube**](https://github.com/cube-js/cube) | **21,361** | Open-source universal semantic layer and metrics API ensuring consistent SQL definitions for ARR, Gross Margin, CAC, and LTV across all BI frontends. |
| [![Redash Stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers) **[Redash**](https://github.com/getredash/redash) | **28,918** | Classic open-source SQL query editor and dashboarding tool supporting dozens of databases, parameterized financial reports, scheduled refreshes, and threshold alerts. |
| [![Apache Doris Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers) **[Apache Doris**](https://github.com/apache/doris) | **16,294** | High-performance real-time analytical database supporting sub-second SQL queries for financial reporting and ad-hoc analysis. |
| [![JupyterLab Stars](https://img.shields.io/github/stars/jupyterlab/jupyterlab?style=social&color=white)](https://github.com/jupyterlab/jupyterlab/stargazers) **[JupyterLab (with JupySQL)**](https://github.com/jupyterlab/jupyterlab) | **15,444** | Foundational open-source interactive computing environment paired with JupySQL and Plotly to combine SQL warehouse queries with Python financial modeling. |
| [![dbt Core Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers) **[dbt Core**](https://github.com/dbt-labs/dbt-core) | **14,270** | Industry-standard analytics engineering framework enabling modular, version-controlled SQL financial transformations, automated reconciliation tests, and audit lineage. |
| [![Trino Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers) **[Trino**](https://github.com/trinodb/trino) | **13,579** | Massively parallel SQL query engine for federated queries across data lakes, warehouses, and transactional databases — ideal for unified financial data access. |
| [![StarRocks Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers) **[StarRocks**](https://github.com/StarRocks/starrocks) | **12,335** | High-performance analytical database with vectorized execution, materialized views, and cost-based optimizer for real-time financial OLAP. |
| [![Grist Stars](https://img.shields.io/github/stars/gristlabs/grist-core?style=social&color=white)](https://github.com/gristlabs/grist-core/stargazers) **[Grist**](https://github.com/gristlabs/grist-core) | **12,176** | Modern open-source relational spreadsheet combining SQL-like relational structure with native Python formulas—ideal for Sigma-style FP&A models and budget-vs-actuals. |
| [![Perspective Stars](https://img.shields.io/github/stars/finos/perspective?style=social&color=white)](https://github.com/finos/perspective/stargazers) **[Perspective (FINOS)**](https://github.com/finos/perspective) | **12,070** | High-performance, WebAssembly-powered interactive analytics and data visualization component built in fintech for pivoting large financial SQL/Arrow datasets in the browser. |
| [![Great Expectations Stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers) **[Great Expectations**](https://github.com/great-expectations/great_expectations) | **11,976** | Automated SQL data quality checks validating ledger balance integrity (`debits == credits`) and revenue completeness. |
| [![Evidence Stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers) **[Evidence**](https://github.com/evidence-dev/evidence) | **7,182** | Code-driven open-source BI framework combining SQL and Markdown to publish clean, version-controlled monthly board packs, P&L narratives, and investor updates. |
| [![Lightdash Stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers) **[Lightdash**](https://github.com/lightdash/lightdash) | **6,284** | Open-source Looker alternative built for dbt that turns governed dbt SQL models and financial metrics into self-service dashboards. |
| [![dlt Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers) **[dlt (data load tool)**](https://github.com/dlt-hub/dlt) | **6,193** | Lightweight open-source Python library for building declarative ELT pipelines that load payment, billing, and accounting APIs into SQL databases cleanly. |
| [![Rill Data Stars](https://img.shields.io/github/stars/rilldata/rill?style=social&color=white)](https://github.com/rilldata/rill/stargazers) **[Rill Data**](https://github.com/rilldata/rill) | **3,023** | Ultra-fast open-source BI-as-Code platform powered by embedded DuckDB and ClickHouse for sub-second slice-and-dice revenue, margin, and transaction exploration. |

### 🔧 Additional Strong Open-Source Options

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| [![SQLGlot Stars](https://img.shields.io/github/stars/tobymao/sqlglot?style=social&color=white)](https://github.com/tobymao/sqlglot/stargazers) **[SQLGlot**](https://github.com/tobymao/sqlglot) | **9,850** | Python SQL parser, transpiler, and optimizer — essential for building cross-dialect financial SQL pipelines and query rewriting. |
| [![Shaper Stars](https://img.shields.io/github/stars/shapeworks/shaper?style=social&color=white)](https://github.com/shapeworks/shaper) | **** | Minimalist, DuckDB-powered open-source BI dashboarding tool built around pure SQL queries. |
| [![Visivo Stars](https://img.shields.io/github/stars/visivo/visivo?style=social&color=white)](https://github.com/visivo/visivo) | **** | Git-native BI-as-Code framework defining SQL queries, financial charts, and dashboards declaratively in YAML. |
| [![Bigcapital Stars](https://img.shields.io/github/stars/bigcapital-io/bigcapital?style=social&color=white)](https://github.com/bigcapital-io/bigcapital) | **** | Modern open-source double-entry accounting platform backed by a clean relational SQL schema for querying real-time P&L, balance sheets, and cash flows. |
| [![Hummingbot / Quantitative Finance](https://img.shields.io/github/stars/hummingbot/hummingbot?style=social&color=white)](https://github.com/hummingbot/hummingbot) **[Hummingbot / Quantitative Finance SQL Toolkits (`gs-quant` / `ffn`)**](https://github.com/hummingbot/hummingbot) | **** | Open-source Python financial analysis libraries paired with SQL databases for risk, return, and portfolio analytics. |

> **Note**: Stars_Counts fetched December 2024. Projects marked `****` — please verify current counts on GitHub. Badges link directly to each repo's stargazers page.

---

## 🏗️ Complete Open-Source Stack Blueprint

**Frameworks for building custom systems**: Combine **Airbyte + dlt** (Stripe/ERP/accounting ingestion), **dbt Core + dbt_stripe** (reconciled MRR/ARR & general ledger SQL marts), **DuckDB** or **ClickHouse** (high-speed analytical SQL compute), **Cube** (governed financial metrics layer), and **Apache Superset**, **Metabase**, or **Evidence** (interactive dashboards & board-ready Markdown+SQL reports) for a complete open-source SQL Financial Analytics stack.

---

## 🤝 How to Contribute


1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.


Star the repo if you find it useful! ⭐

---

## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing your favorite tools
- 📢 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and growing! Thank you! 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-SQL-Financial-Analytics&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-SQL-Financial-Analytics&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-SQL-Financial-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-SQL-Financial-Analytics&type=date&legend=top-left)

---

## ⚠️ Disclaimer

This list is curated for informational purposes only. Pricing, features, and company metrics change frequently — always verify with vendors before making decisions. Inclusion does not imply endorsement. Open-source Stars_Counts are point-in-time snapshots.

---

*Generated with ❤️ for the SQL-First Financial Analytics community*
