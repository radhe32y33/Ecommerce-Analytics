# E-Commerce Customer & Revenue Analytics

SQL-driven analytics project on the Online Retail transactional dataset, translated into a Power BI dashboard for customer segmentation, retention tracking, and revenue performance monitoring.

`SQL` · `Power BI` · `Customer Analytics` · `RFM Segmentation` · `Cohort Analysis`

---

## Overview

This project analyzes over 200,000 e-commerce transactions to uncover customer behavior, revenue trends, and product performance for an online UK-based retailer selling giftware, with orders spanning 37 countries. The analysis moves through data cleaning, revenue and product KPIs, customer value segmentation (RFM), cohort-based retention, and Pareto (80/20) analysis — all built in SQL and visualized in an interactive Power BI dashboard.

**At a glance (sample dataset):**

| Metric | Value |
| --- | --- |
| Transactions analyzed | 200,000+ |
| Unique customers | 4,275 |
| Unique orders (invoices) | 17,512 |
| Countries | 37 |
| Total revenue | ~$4.42M |
| SQL queries/analyses | 30+ |

---

## Objectives

* Quantify overall revenue, order, and customer-level KPIs (AOV, revenue per customer, items per order)
* Identify top-performing products, customers, and countries by revenue and volume
* Segment customers by value (RFM: Recency, Frequency, Monetary)
* Track retention behavior through cohort analysis
* Measure revenue concentration using Pareto (80/20) analysis
* Present findings in a decision-ready Power BI dashboard

---

## Repository Structure

```text
├── P2analysis.sql                     # Full SQL analysis script (Phases 1–9)
├── E-Commerce.pbix                    # Power BI dashboard (5 report pages)
├── online_retail_sample.csv           # Sample of the cleaned transactional dataset
├── country_summary.csv                # Aggregated revenue/orders/customers by country
├── Detailed_RFM_Table_generated.csv   # Customer-level RFM scores and segments
└── README.md

```

---

## Tools & Techniques

* **MySQL** — data cleaning, aggregation, and analysis
* CTEs (Common Table Expressions)
* Window functions (`ROW_NUMBER`, `NTILE`, `SUM() OVER`, `COUNT() OVER`)
* Date/time transformation (`STR_TO_DATE`, `DATEDIFF`, `TIMESTAMPDIFF`)
* Conditional segmentation logic (`CASE WHEN`)


* **Power BI** — interactive dashboard design and data modeling

---

## Analysis Phases (SQL)

The SQL script (`P2analysis.sql`) is organized into progressive analytical phases:

| Phase | Focus | Key Queries |
| --- | --- | --- |
| Data Exploration | Row counts, unique customers/orders/countries, date range | Baseline dataset profiling |
| Revenue & Order KPIs | Total revenue, AOV, revenue per customer, items per order, orders per customer | Core business metrics |
| Trend Analysis | Monthly revenue trend | Time-series revenue tracking |
| Customer Analysis | Top customers by revenue/orders, purchase frequency distribution, repeat customers | Customer behavior baseline |
| Phase 4 — Product Analysis | Top products by revenue & quantity, unique product count, avg. revenue/product | Product performance |
| Phase 5 — Country Analysis | Revenue, customers, orders, and revenue/customer by country | Geographic performance |
| Phase 6 — Customer Value Analysis | Top/bottom 20 customers, revenue by value segment (High/Medium/Low) | Value tiering |
| Data Fix | Converted `InvoiceDate` string to proper `DATETIME` for time-based analysis | Data quality |
| Phase 7 — RFM Analysis | Recency, Frequency, Monetary scoring; customer segmentation into **Champions**, **Loyal Customers**, **Recent Customers**, **At Risk** | Customer segmentation |
| Cohort Analysis | First-purchase month cohorts, cohort sizing | Acquisition tracking |
| Phase 8 — Retention Matrix | Month-over-month retention by cohort using `TIMESTAMPDIFF` | Retention measurement |
| Phase 9 — Pareto Analysis | Revenue share by customer decile, top 10%/20% revenue contribution | Revenue concentration (80/20 rule) |

---

## Power BI Dashboard

The dashboard (`E-Commerce.pbix`) contains the following report pages:

* **Executive Overview** — top-line revenue, order, and customer KPIs at a glance
* **Customer Analytics** — customer segmentation and value distribution
* **Product & Geographic Analysis** — top products and cross-market performance
* **Geographic Analytics** — revenue and customer breakdown by country

> Open `E-Commerce.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/?utm_source=gemini) to explore interactively.

---

## Key Insights

* **UK dominance:** The United Kingdom drives the large majority of revenue (~$3.6M) and customers (3,859), but international markets like the Netherlands, EIRE, and Australia show a notably higher revenue-per-customer, hinting at smaller but higher-value customer bases abroad.
* **Customer concentration:** Revenue is heavily concentrated in a small share of customers, consistent with Pareto (80/20) dynamics — a small top decile accounts for a disproportionate share of total revenue.
* **RFM segmentation** of ~4,275 customers breaks down as:
| Segment | Customers |
| --- | --- |
| At Risk | 2,499 |
| Recent Customers | 1,079 |
| Loyal Customers | 615 |
| Champions | 82 |


The large **"At Risk"** segment signals a significant retention opportunity, while **Champions** — though the smallest group — represent the highest-value, most engaged customers worth prioritizing for retention campaigns.

---

## Dataset

Based on the **Online Retail** dataset (UK-based online retailer, giftware transactions). This repository includes a representative sample (`online_retail_sample.csv`) along with pre-aggregated outputs (`country_summary.csv`, `Detailed_RFM_Table_generated.csv`) generated from the full SQL analysis.

**Fields:** `Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `Price`, `Customer ID`, `Country`

---

## Future Improvements

* Add cohort retention heatmap visualization directly in Power BI
* Incorporate product-category-level segmentation
* Build a customer lifetime value (CLV) prediction model
* Automate the SQL pipeline with a scheduled ETL process
