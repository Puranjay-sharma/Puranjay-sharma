# Puranjay Sharma — Data Analytics & BI Portfolio

**Micro-Niche Business Intelligence · SQL · Python · Power BI (`.pbip` / TMDL / DAX) · Interactive Web Dashboards**

I build audit-verified analytics pipelines, executive reports, and interactive BI dashboards that help coffee shop operators, e-commerce brands, finance teams, and HR leaders make clear revenue and retention decisions.

---

## Featured Portfolio Case Studies *(All CI-Verified + Live Browser Demos)*

| Domain | Project | Key Business Findings | Live Demo | Source Repo |
| :--- | :--- | :--- | :--- | :--- |
| **Retail / POS** | **Coffee Shop Sales & Menu Performance** (`149,116` POS lines, USD) | Uncovered Feb calendar-day illusion (`+3.21%` daily growth), Store Unit/Line vs Price/Unit split (`+$25.8K/yr` scenario), 7-day weekend parity, & Lower Manhattan post-18:00 drop (`3.26%`) | [Interactive Demo](https://puranjay-sharma.github.io/coffee-shop-sales-analytics/) | [coffee-shop-sales-analytics](https://github.com/Puranjay-sharma/coffee-shop-sales-analytics) |
| **E-Commerce** | **E-Commerce Sales, Repeat Rate & RFM** (`541,909` raw lines, GBP) | Audited duplicates/cancellations (`-£608.7K`), `65.58%` repeat rate, `9%` VIPs = `51.3%` rev, `£1.47M` At-Risk pool, zero-Saturday trading & Dec 9-day run-rate surge (`£64.6K/d`) | [Interactive Demo](https://puranjay-sharma.github.io/ecommerce-rfm-customer-analytics/) | [ecommerce-rfm-customer-analytics](https://github.com/Puranjay-sharma/ecommerce-rfm-customer-analytics) |
| **Finance / FP&A** | **Business Finance, P&L & Cash Flow** (`4,469` balanced GL lines, USD) | Verified `$94.16M` zero-sum Trial Balance, `5.5×` operating margin scale (`1.56% -> 8.53%`) over flat `$1.39M/mo` fixed costs, & isolated `-$1.04M` Feb operating cash dip | [Interactive Demo](https://puranjay-sharma.github.io/business-finance-profitability-analytics/) | [business-finance-profitability-analytics](https://github.com/Puranjay-sharma/business-finance-profitability-analytics) |
| **People / HR** | **HR Workforce Attrition Case Study** (`1,470` sample staff records) | Exposed **3× OverTime attrition (`30.5% vs 10.4%`)**, `39.8%` Sales Rep & `34.9%` Year-1 churn, equity lock-in (`24.4% -> 7.6%`), & workplace-only CV Logistic Regression (`0.8281` ROC-AUC, no age/gender features) flagging `70` retained profiles | [Interactive Demo](https://puranjay-sharma.github.io/hr-employee-attrition-analytics/) | [hr-employee-attrition-analytics](https://github.com/Puranjay-sharma/hr-employee-attrition-analytics) |

---

## Engineering & QA Standards Across Every Repo
- **Star-Schema Modeling:** Normalized `fact_*` + `dim_*` CSVs and source-controlled Power BI `.pbip` (`PBIR + TMDL`) with `Auto Date/Time` disabled and explicit DAX measure libraries.
- **Zero-Trust GitHub Actions CI:** Automated verification asserting zero nulls, unique primary keys, date-range integrity, bidirectional foreign keys, exact raw-to-warehouse numerical parity, and verified SQLite CTE/window queries on every commit.
- **Business-First Delivery:** Plain-English executive reports distinguishing gross revenue vs. net profitability, calendar-day normalization, and scenario-based (never guaranteed) sensitivity estimates.
