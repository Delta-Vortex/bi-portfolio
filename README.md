# BI Portfolio

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-5B6770?style=flat-square)
![SQL Server](https://img.shields.io/badge/SQL_Server-A91D22?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square)
![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?style=flat-square)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square)

Business intelligence projects that take raw data to a finished management report: SQL pipelines, data models, DAX measures and interactive Power BI reports. In each project the reported figures are checked against an independent calculation, and the findings lead to recommendations with documented limitations.

These are portfolio simulations, not commercial work. The business requests are simulated, and the data is public, sample or synthetic.

**Contents:** [Projects](#projects) · [Tools](#tools-and-technologies) · [Competencies](#competencies) · [Method](#reporting-method)

## Projects

| Project | Business question | Main result |
|---|---|---|
| [Retail Sales](#bi-001-retail-sales-intelligence) | Where does revenue come from? | The largest international market depends on one customer for 98% of its revenue |
| [Marketplace Operations](#bi-002-marketplace-operations-intelligence) | Why do deliveries run late? | Delivery got faster but less reliable: the late rate more than doubled in a year |
| [Financial Performance](#bi-003-financial-performance-intelligence) | Why do results differ from budget? | Lower gross profit explains 88% of the profit shortfall |
| [Subscription Retention](#bi-004-subscription-retention-intelligence) | When and why do subscribers leave? | Cancellations are a poor measure of churn (synthetic data) |
| [Digital Commerce](#bi-005-digital-commerce-intelligence) | Why do visitors not become customers? | 64.4% of sessions at the cart stage of the ordered funnel do not reach checkout |

### BI-001: Retail Sales Intelligence

**Repository:** [retail-sales-intelligence](https://github.com/Delta-Vortex/retail-sales-intelligence)

[![Sales overview page](https://raw.githubusercontent.com/Delta-Vortex/retail-sales-intelligence/main/docs/images/01_sales_overview.png)](https://github.com/Delta-Vortex/retail-sales-intelligence)

| | |
|---|---|
| Objective | Replace raw transaction exports with one report on sales, products, customers and markets |
| Data | UCI Online Retail, 541,909 rows (CC BY 4.0) |
| Results | £9,998,488.95 net revenue reported, with 30,208 of 30,208 Power BI figures matching an independent SQL calculation |
| Key finding | The Netherlands is the largest international market, but 98% of its revenue comes from one customer |
| Deliverables | Five-page Power BI report, star schema, DAX measures, Power Query transformations, SQL validation and documentation |
| Tools | Power BI, Power Query, DAX, SQL, DuckDB, Python |

### BI-002: Marketplace Operations Intelligence

**Repository:** [marketplace-operations-intelligence](https://github.com/Delta-Vortex/marketplace-operations-intelligence)

[![Executive overview page](https://raw.githubusercontent.com/Delta-Vortex/marketplace-operations-intelligence/main/docs/images/01_executive_overview.png)](https://github.com/Delta-Vortex/marketplace-operations-intelligence)

| | |
|---|---|
| Objective | Show where marketplace deliveries run late, how delays relate to reviews, and what operations should investigate first |
| Data | Olist Brazilian E-Commerce, 99,441 orders in related tables (CC BY-NC-SA 4.0) |
| Results | 6.8% of measured deliveries were late, with 25,603 of 25,603 Power BI figures matching an independent SQL calculation |
| Key finding | Delivery got faster but less reliable: the January to July late rate rose from 3.63% in 2017 to 7.94% in 2018 |
| Deliverables | Five-page Power BI report, data model, DAX measures, Power Query transformations, SQL analysis, 65 automated checks and documentation |
| Tools | Power BI, Power Query, DAX, SQL, DuckDB, Python |

### BI-003: Financial Performance Intelligence

**Repository:** [financial-performance-intelligence](https://github.com/Delta-Vortex/financial-performance-intelligence)

[![Executive financial summary page](https://raw.githubusercontent.com/Delta-Vortex/financial-performance-intelligence/main/docs/images/01_executive_summary.png)](https://github.com/Delta-Vortex/financial-performance-intelligence)

| | |
|---|---|
| Objective | Explain why financial results differ from budget, which units underperform and what management should do first |
| Data | Microsoft AdventureWorksDW2022, a sample finance warehouse with 39,409 finance postings (MIT License) |
| Results | Operating profit 21.2% below budget in estimated USD, with 45,336 of 45,336 Power BI figures and 91 of 91 Excel figures matching SQL |
| Key finding | Revenue missed budget in all 12 months, and lower gross profit explains 88% of the profit shortfall |
| Limitation | The source has no currency information, so the exchange rates are inferred and documented |
| Deliverables | Six-page Power BI report, Excel workbook with live formulas, PivotTables and scenarios, T-SQL views, 46 automated tests and documentation |
| Tools | SQL Server, T-SQL, Power BI, DAX, Power Query, Excel, Python |

### BI-004: Subscription Retention Intelligence

**Repository:** [subscription-retention-intelligence](https://github.com/Delta-Vortex/subscription-retention-intelligence)

[![Executive overview page, synthetic data](https://raw.githubusercontent.com/Delta-Vortex/subscription-retention-intelligence/main/docs/images/01_executive_overview.png)](https://github.com/Delta-Vortex/subscription-retention-intelligence)

| | |
|---|---|
| Objective | Show when subscribers leave, which segments churn most and where retention work should start |
| Data | Synthetic data, 60,000 invented customers. Built for the KKBox churn data on Kaggle, whose results are not published because the competition rules do not clearly allow it |
| Results | 7,643 of 7,643 Power BI figures match PostgreSQL, and 507,471 of 507,471 customer expiries match an independent Python calculation |
| Key finding | In the synthetic data, 65% of churned subscribers never cancelled, and 42% of those who did cancel subscribed again within 30 days, so cancellations are a poor measure of churn |
| Limitation | Differences between groups are associations, and outcomes after February 2017 are not yet known |
| Deliverables | Six-page Power BI report, SQL subscription histories, cohort analysis, retention curves, statistical comparison, 58 automated tests and documentation |
| Tools | PostgreSQL, SQL, Power BI, DAX, Power Query, Python |

### BI-005: Digital Commerce Intelligence

**Repository:** [digital-commerce-intelligence](https://github.com/Delta-Vortex/digital-commerce-intelligence)

[![Executive overview page](https://raw.githubusercontent.com/Delta-Vortex/digital-commerce-intelligence/main/docs/images/01_executive_overview.png)](https://github.com/Delta-Vortex/digital-commerce-intelligence)

| | |
|---|---|
| Objective | Show why website visitors do not become customers, which channels bring buyers and what to improve first |
| Data | Google's obfuscated GA4 sample of the Google Merchandise Store, 4,295,584 events in BigQuery. Not verified commercial performance of Google |
| Results | 9,184 of 9,184 Power BI figures match BigQuery, and 77,317 of 77,317 sessions reach the same funnel stage in an independent Python calculation |
| Key finding | In the ordered funnel, 64.4% of sessions that reach the cart stage do not reach checkout, so this is the first stage to investigate |
| Limitation | Tracking has gaps: 29% of sessions have an unknown channel, and most purchases in the last six days have no amount |
| Deliverables | Six-page Power BI report with an interactive scenario, GoogleSQL pipeline, ordered conversion funnel, 73 automated tests and documentation |
| Tools | BigQuery, GoogleSQL, Power BI, DAX, Power Query, Python |

## Tools and technologies

| Area | Tools |
|---|---|
| Reporting | Power BI, DAX, Power Query, Excel |
| Databases and SQL | SQL Server (T-SQL), PostgreSQL, BigQuery (GoogleSQL), DuckDB |
| Validation and automation | Python, automated tests |
| Version control | Git, GitHub, Power BI projects saved as text files |

## Competencies

| Competency | Shown in |
|---|---|
| Interactive Power BI reports and DAX measures | All projects |
| Data modelling with fact and dimension tables | All projects |
| Reconciliation of reports against an independent calculation | All projects |
| Data quality analysis and documented business rules | All projects |
| SQL pipelines in a database or cloud data warehouse | Financial Performance, Subscription Retention, Digital Commerce |
| Budget and variance analysis | Financial Performance |
| Excel reporting with live formulas and PivotTables | Financial Performance |
| Cohort, churn and retention analysis | Subscription Retention |
| Conversion funnel and marketing attribution | Digital Commerce |
| Statistical comparison of groups | Subscription Retention, Digital Commerce |
| Interactive scenarios | Financial Performance, Subscription Retention, Digital Commerce |

## Reporting method

1. **Questions and definitions first.** Every report page answers a business question, and the business rules are written down.
2. **Figures are checked twice.** The measures in the report are compared with a separate calculation in SQL or Python.
3. **Data problems stay visible.** Missing or unreliable data is shown in the report and not hidden in the totals.
4. **Associations are not presented as causes.** Scenarios are labelled as illustrations, not forecasts.
5. **Limitations are reported.** Each project states what its figures can and cannot show.
