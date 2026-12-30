# BI Portfolio

![Status](https://img.shields.io/badge/Status-Under_development-lightgrey?style=flat-square)

Business intelligence and reporting analytics projects.

This portfolio is under development. New projects are added as they are completed. The projects are portfolio simulations built on public data, not commercial work.

**Contents:** [Projects](#projects) · [Planned areas](#planned-areas)

## Projects

### BI-001: Retail Sales Intelligence

**Repository:** [retail-sales-intelligence](https://github.com/Delta-Vortex/retail-sales-intelligence)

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

| | |
|---|---|
| Objective | Show why website visitors do not become customers, which channels bring buyers and what to improve first |
| Data | Google's obfuscated GA4 sample of the Google Merchandise Store, 4,295,584 events in BigQuery. Not verified commercial performance of Google |
| Results | 9,184 of 9,184 Power BI figures match BigQuery, and 77,317 of 77,317 sessions reach the same funnel stage in an independent Python calculation |
| Key finding | In the ordered funnel, 64.4% of sessions that reach the cart stage do not reach checkout, so this is the first stage to investigate |
| Limitation | Tracking has gaps: 29% of sessions have an unknown channel, and most purchases in the last six days have no amount |
| Deliverables | Six-page Power BI report with an interactive scenario, GoogleSQL pipeline, ordered conversion funnel, 73 automated tests and documentation |
| Tools | BigQuery, GoogleSQL, Power BI, DAX, Power Query, Python |

## Planned areas

| Area | Planned content |
|---|---|
| Business Intelligence | Metrics and dashboards that answer a defined business question |
| Reporting Analytics | Reports with documented sources and definitions |
| SQL and database analysis | Queries, data checks and analysis |
| Power BI | Interactive reports and measures |
| Data modelling | Relationships, fact and dimension tables |
| Reporting automation | Scheduled data refresh and report delivery |
