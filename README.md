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
| [Digital Commerce](#bi-005-digital-commerce-intelligence) | Why do visitors not become customers? | 64.4% of sessions at the cart stage of the ordered funnel do not reach checkout (from 26 November, when cart tracking is in place) |

### BI-001: Retail Sales Intelligence

**Repository:** [retail-sales-intelligence](https://github.com/Delta-Vortex/retail-sales-intelligence)

[![Sales overview page](https://raw.githubusercontent.com/Delta-Vortex/retail-sales-intelligence/main/docs/images/01_sales_overview.png)](https://github.com/Delta-Vortex/retail-sales-intelligence)

| | |
|---|---|
| Objective | Replace raw transaction exports with one report on sales, products, customers and markets |
| Data | UCI Online Retail, 541,909 rows (CC BY 4.0) |
| Results | £9,998,488.95 net revenue reported, with 30,208 of 30,208 Power BI figures matching an independent SQL calculation |
| **Finding** | The Netherlands is the largest international market, but 98% of its revenue comes from one customer |
| **Implication** | A ranking by revenue makes the Netherlands look like a strong market, when the revenue depends on keeping one account |
| **Recommendation** | Report customer counts next to country revenue, and manage the Netherlands and Australia as key accounts rather than markets |
| Deliverables | Five-page Power BI report, star schema, DAX measures, Power Query transformations, SQL validation and documentation |
| Tools | Power BI, Power Query, DAX, SQL, DuckDB, Python |

**Report pages:** [Sales overview](https://github.com/Delta-Vortex/retail-sales-intelligence/blob/main/docs/images/01_sales_overview.png) · [Products](https://github.com/Delta-Vortex/retail-sales-intelligence/blob/main/docs/images/02_product_performance.png) · [Customers](https://github.com/Delta-Vortex/retail-sales-intelligence/blob/main/docs/images/03_customer_activity.png) · [Markets](https://github.com/Delta-Vortex/retail-sales-intelligence/blob/main/docs/images/04_geographical_markets.png) · [Data quality](https://github.com/Delta-Vortex/retail-sales-intelligence/blob/main/docs/images/05_data_quality.png)

**Documentation:** [Findings and recommendations](https://github.com/Delta-Vortex/retail-sales-intelligence/blob/main/docs/findings.md) · [Data model](https://github.com/Delta-Vortex/retail-sales-intelligence/blob/main/docs/data_model.md) · [Validation](https://github.com/Delta-Vortex/retail-sales-intelligence/blob/main/docs/validation.md)

### BI-002: Marketplace Operations Intelligence

**Repository:** [marketplace-operations-intelligence](https://github.com/Delta-Vortex/marketplace-operations-intelligence)

[![Executive overview page](https://raw.githubusercontent.com/Delta-Vortex/marketplace-operations-intelligence/main/docs/images/01_executive_overview.png)](https://github.com/Delta-Vortex/marketplace-operations-intelligence)

| | |
|---|---|
| Objective | Show where marketplace deliveries run late, how delays relate to reviews, and what operations should investigate first |
| Data | Olist Brazilian E-Commerce, 99,441 orders in related tables (CC BY-NC-SA 4.0) |
| Results | 6.8% of measured deliveries were late, with 25,603 of 25,603 Power BI figures matching an independent SQL calculation |
| **Finding** | Delivery got faster but less reliable: the January to July late rate rose from 3.63% in 2017 to 7.94% in 2018 |
| **Implication** | Delivery time alone hides the problem. Late orders get a negative review in 62.4% of cases, against 9.3% of on-time orders. This is an association, not a proven cause |
| **Recommendation** | Track the late rate and delivery time together, and start with carrier transit from São Paulo to Rio de Janeiro |
| Deliverables | Five-page Power BI report, data model, DAX measures, Power Query transformations, SQL analysis, 65 automated checks and documentation |
| Tools | Power BI, Power Query, DAX, SQL, DuckDB, Python |

**Report pages:** [Overview](https://github.com/Delta-Vortex/marketplace-operations-intelligence/blob/main/docs/images/01_executive_overview.png) · [Delivery](https://github.com/Delta-Vortex/marketplace-operations-intelligence/blob/main/docs/images/02_delivery_performance.png) · [Customer experience](https://github.com/Delta-Vortex/marketplace-operations-intelligence/blob/main/docs/images/03_customer_experience.png) · [Sellers and regions](https://github.com/Delta-Vortex/marketplace-operations-intelligence/blob/main/docs/images/04_seller_and_regional_performance.png) · [Data quality](https://github.com/Delta-Vortex/marketplace-operations-intelligence/blob/main/docs/images/05_data_quality.png)

**Documentation:** [Findings and recommendations](https://github.com/Delta-Vortex/marketplace-operations-intelligence/blob/main/docs/findings.md) · [Data model](https://github.com/Delta-Vortex/marketplace-operations-intelligence/blob/main/docs/data_model.md) · [Validation](https://github.com/Delta-Vortex/marketplace-operations-intelligence/blob/main/docs/validation.md)

### BI-003: Financial Performance Intelligence

**Repository:** [financial-performance-intelligence](https://github.com/Delta-Vortex/financial-performance-intelligence)

[![Executive financial summary page](https://raw.githubusercontent.com/Delta-Vortex/financial-performance-intelligence/main/docs/images/01_executive_summary.png)](https://github.com/Delta-Vortex/financial-performance-intelligence)

| | |
|---|---|
| Objective | Explain why financial results differ from budget, which units underperform and what management should do first |
| Data | Microsoft AdventureWorksDW2022, a sample finance warehouse with 39,409 finance postings (MIT License) |
| Results | Operating profit 21.2% below budget in estimated USD, with 45,336 of 45,336 Power BI figures and 91 of 91 Excel figures matching SQL |
| **Finding** | Revenue missed budget in all 12 months of FY2011, and lower gross profit explains 88% of the profit shortfall |
| **Implication** | Cost control alone would not close the gap, because higher expenses explain only 12% of it |
| **Recommendation** | Review how sales budgets are set, starting with Southwest and Northeast. The data cannot show whether the budgets were too high or the sales too low |
| Limitation | The source has no currency information, so the exchange rates are inferred and documented |
| Deliverables | Six-page Power BI report, Excel workbook with live formulas, PivotTables and scenarios, T-SQL views, 46 automated tests and documentation |
| Tools | SQL Server, T-SQL, Power BI, DAX, Power Query, Excel, Python |

**Report pages:** [Summary](https://github.com/Delta-Vortex/financial-performance-intelligence/blob/main/docs/images/01_executive_summary.png) · [Budget vs actual](https://github.com/Delta-Vortex/financial-performance-intelligence/blob/main/docs/images/02_budget_vs_actual.png) · [Profit and loss](https://github.com/Delta-Vortex/financial-performance-intelligence/blob/main/docs/images/03_profit_and_loss.png) · [Departments and organisations](https://github.com/Delta-Vortex/financial-performance-intelligence/blob/main/docs/images/04_departments_and_organisations.png) · [Planning](https://github.com/Delta-Vortex/financial-performance-intelligence/blob/main/docs/images/05_financial_planning.png) · [Currency and data notes](https://github.com/Delta-Vortex/financial-performance-intelligence/blob/main/docs/images/06_currency_and_data_notes.png)

**Documentation:** [Findings and recommendations](https://github.com/Delta-Vortex/financial-performance-intelligence/blob/main/docs/findings.md) · [Data model](https://github.com/Delta-Vortex/financial-performance-intelligence/blob/main/docs/data_model.md) · [Validation](https://github.com/Delta-Vortex/financial-performance-intelligence/blob/main/docs/validation.md)

### BI-004: Subscription Retention Intelligence

**Repository:** [subscription-retention-intelligence](https://github.com/Delta-Vortex/subscription-retention-intelligence)

[![Executive overview page, synthetic data](https://raw.githubusercontent.com/Delta-Vortex/subscription-retention-intelligence/main/docs/images/01_executive_overview.png)](https://github.com/Delta-Vortex/subscription-retention-intelligence)

| | |
|---|---|
| Objective | Show when subscribers leave, which segments churn most and where retention work should start |
| Data | Synthetic data, 60,000 invented customers. Built for the KKBox churn data on Kaggle, whose results are not published because the competition rules do not clearly allow it |
| Results | 7,643 of 7,643 Power BI figures match PostgreSQL, and 507,471 of 507,471 customer expiries match an independent Python calculation |
| **Finding** | In the synthetic data, 65% of churned subscribers never cancelled, and 42% of those who did cancel subscribed again within 30 days |
| **Implication** | Cancellations are a poor measure of churn: they miss most of the customers who leave and include many who come back |
| **Recommendation** | Measure churn as 30 days without a new subscription, and start retention work with paid monthly plans on manual renewal |
| Limitation | Differences between groups are associations, and outcomes after February 2017 are not yet known |
| Deliverables | Six-page Power BI report, SQL subscription histories, cohort analysis, retention curves, statistical comparison, 58 automated tests and documentation |
| Tools | PostgreSQL, SQL, Power BI, DAX, Power Query, Python |

**Report pages:** [Overview](https://github.com/Delta-Vortex/subscription-retention-intelligence/blob/main/docs/images/01_executive_overview.png) · [Cohorts](https://github.com/Delta-Vortex/subscription-retention-intelligence/blob/main/docs/images/02_cohort_analysis.png) · [Churn](https://github.com/Delta-Vortex/subscription-retention-intelligence/blob/main/docs/images/03_churn_investigation.png) · [Lifecycle](https://github.com/Delta-Vortex/subscription-retention-intelligence/blob/main/docs/images/04_customer_lifecycle.png) · [Retention opportunities](https://github.com/Delta-Vortex/subscription-retention-intelligence/blob/main/docs/images/05_retention_opportunities.png) · [Data quality](https://github.com/Delta-Vortex/subscription-retention-intelligence/blob/main/docs/images/06_data_quality.png)

**Documentation:** [Findings and recommendations](https://github.com/Delta-Vortex/subscription-retention-intelligence/blob/main/docs/findings.md) · [Data model](https://github.com/Delta-Vortex/subscription-retention-intelligence/blob/main/docs/data_model.md) · [Validation](https://github.com/Delta-Vortex/subscription-retention-intelligence/blob/main/docs/validation.md)

### BI-005: Digital Commerce Intelligence

**Repository:** [digital-commerce-intelligence](https://github.com/Delta-Vortex/digital-commerce-intelligence)

[![Executive overview page](https://raw.githubusercontent.com/Delta-Vortex/digital-commerce-intelligence/main/docs/images/01_executive_overview.png)](https://github.com/Delta-Vortex/digital-commerce-intelligence)

| | |
|---|---|
| Objective | Show why website visitors do not become customers, which channels bring buyers and what to improve first |
| Data | Google's obfuscated GA4 sample of the Google Merchandise Store, 4,295,584 events in BigQuery. Not verified commercial performance of Google |
| Results | 9,184 of 9,184 Power BI figures match BigQuery, and 77,317 of 77,317 sessions reach the same funnel stage in an independent Python calculation |
| **Finding** | In the ordered funnel from 26 November, 64.4% of sessions that reach the cart stage do not reach checkout |
| **Implication** | This is the largest loss that the tracking supports. The earlier drops look larger, but product views are not recorded on many pages |
| **Recommendation** | Repair the tracking first, then test the basket page: visible shipping cost, a clear button and guest checkout |
| Limitation | Cart additions were not tracked reliably before 26 November, so funnel conclusions start on that date. Other gaps: 29% of sessions have an unknown channel, and most purchases in the last six days have no amount |
| Deliverables | Six-page Power BI report with an interactive scenario, GoogleSQL pipeline, ordered conversion funnel, 73 automated tests and documentation |
| Tools | BigQuery, GoogleSQL, Power BI, DAX, Power Query, Python |

**Report pages:** [Overview](https://github.com/Delta-Vortex/digital-commerce-intelligence/blob/main/docs/images/01_executive_overview.png) · [Acquisition](https://github.com/Delta-Vortex/digital-commerce-intelligence/blob/main/docs/images/02_acquisition_performance.png) · [Funnel](https://github.com/Delta-Vortex/digital-commerce-intelligence/blob/main/docs/images/03_conversion_funnel.png) · [Products](https://github.com/Delta-Vortex/digital-commerce-intelligence/blob/main/docs/images/04_product_intelligence.png) · [Growth opportunities](https://github.com/Delta-Vortex/digital-commerce-intelligence/blob/main/docs/images/05_growth_opportunities.png) · [Data quality](https://github.com/Delta-Vortex/digital-commerce-intelligence/blob/main/docs/images/06_data_quality.png)

**Documentation:** [Findings and recommendations](https://github.com/Delta-Vortex/digital-commerce-intelligence/blob/main/docs/findings.md) · [Data model](https://github.com/Delta-Vortex/digital-commerce-intelligence/blob/main/docs/data_model.md) · [Validation](https://github.com/Delta-Vortex/digital-commerce-intelligence/blob/main/docs/validation.md)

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
