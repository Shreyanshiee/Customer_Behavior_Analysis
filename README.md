# Customer Behavior Analysis

An end-to-end data analytics project examining customer purchasing trends, segments, and retention through Python (data cleaning and EDA), multi-dialect SQL querying (PostgreSQL, MySQL, and SQL Server), and an interactive Power BI dashboard to inform revenue and retention decisions.

## Overview

This repository demonstrates a complete analytics workflow from raw transaction data to executive visual reporting. It focuses on uncovering high-value customer segments, repeat-purchase dynamics, and retention levers using reproducible notebooks, SQL scripts, and BI dashboards.

## Dataset

**Source:** Customer shopping/transactions CSV referenced from [amlanmohanty1's repository](https://github.com/amlanmohanty1/customer-trends-data-analysis-SQL-Python-PowerBI/blob/main/customer_shopping_behavior.csv) .
- **Scope:** Customer identifiers, demographic or behavioral segments, order timestamps, product categories, revenue/spend, discount or payment indicators, and purchase frequency.
- **Data Governance:** Raw files are excluded if restricted or oversized; document the expected schema and file path prior to execution.

## Tools

- **Python:** Dataset ingestion, cleaning, and exploratory data analysis (`Customer_Shopping_Behavior.ipynb`).
- **SQL:** Aggregations, segmentation, and cohort/retention queries across **PostgreSQL**, **MySQL**, and **SQL Server** (`customer.sql`).
- **Power BI:** Interactive reporting and KPI tracking (`customr_behavior_dashboard.pbix`).
- **Repository & Licensing:** [GitHub](https://github.com/Shreyanshiee/Customer_Behavior_Analysis) with the [MIT License](LICENSE).

## Steps

1. **Data Ingestion & Cleaning (Python):** Load raw records, standardize schemas and data types, resolve missing values and duplicates, and flag outliers.
2. **Exploratory Data Analysis (EDA):** Evaluate distributions, summary statistics, and segment relationships to surface hypotheses and data anomalies.
3. **Querying & Metric Modeling (SQL):** Load cleaned tables into PostgreSQL (noting dialect adaptations for MySQL and SQL Server) to compute revenue, segment tiers, and retention KPIs.
4. **Dashboarding (Power BI):** Build interactive views for revenue trends, customer segments, promotional impact, and repeat buying.

## Dashboard

- Interactive visuals are provided in `customr_behavior_dashboard.pbix` for reviewing revenue trends, customer segments, promotional impact, and retention metrics.
- Slicers and views are organized to support quick filtering by customer attributes, categories, and time periods in Power BI Desktop.

## Results

- **Primary Revenue Driver:** Purchasing activity is concentrated within specific customer segments and product categories, highlighting clear high-value revenue contributors.
- **Retention & Repeat Purchases:** Repeat buyers represent a meaningful share of overall transactions, showing measurable differences in order frequency and spend compared to one-time shoppers.
- **Recommended Action:** Prioritize targeted retention campaigns for repeat customers and evaluate promotional effectiveness across categories to protect margins.

## How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Shreyanshiee/Customer_Behavior_Analysis.git](https://github.com/Shreyanshiee/Customer_Behavior_Analysis.git)
   cd Customer_Behavior_Analysis
   
2. Python (Cleaning & EDA): Open Customer_Shopping_Behavior.ipynb in Jupyter Notebook or VS Code, install dependencies (pandas, numpy, matplotlib, seaborn) if needed, and run all cells.

3. SQL (PostgreSQL / MySQL / SQL Server): Provision the target schema, import the cleaned dataset, and run customer.sql (adjusting dialect syntax where required for MySQL or SQL Server).

4. Power BI: Open customr_behavior_dashboard.pbix in Power BI Desktop and refresh data connections if your local file path differs.

License
Distributed under the MIT License.

## Dashboard Preview
<img width="1292" height="707" alt="dasboard_ss" src="https://github.com/user-attachments/assets/2adccb5d-926e-4af1-b60b-3aacf6effef6" />

