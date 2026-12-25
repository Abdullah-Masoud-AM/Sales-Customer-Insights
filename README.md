# Retail Sales Analytics: Data Cleaning, SQL & Power BI

An end-to-end retail sales analytics project covering **50,000 sales transactions** (`$91,504,901.53` total revenue across `80` products and `2,000` customers), cleaned and modeled in Excel, queried in SQL Server, and visualized in Power BI across **Customer** and **Sales** report pages.

## Project Overview
This project takes retail sales data through data cleaning, dimensional modeling, SQL querying, and interactive dashboard reporting:
* **Excel (`cleaning_with_excel.xlsx`):** Structures the cleaned fact table and dimension tables, builds Pivot Tables for top customers, top products, and product quantities, and sets up a product report sheet.
* **SQL Server (`SQLQuery1.sql`):** Runs analytical queries for top performers, age and city breakdowns, repeat customer rate, customer lifetime value (CLV), average order value (AOV), customer spending tiers, revenue concentration (Pareto / 80-20), and unit price vs. quantity trends.
* **Power BI (`Dashboard.pbix`):** Presents interactive visual reporting across `Customer` and `Sales` pages.

## Repository Contents
* `cleaning_with_excel.xlsx` — Cleaned fact/dimension tables (`fact sales cleaned`, `Dim_Customer`, `Dim_Product`, `Dim_SubCategory`, `Dim_Category`, `Dim_Location`, `Dim_Country`, `Dim_Date`), `Pivot Tables`, and `Report` sheet
* `SQLQuery1.sql` — SQL Server queries for customer, product, category, city, revenue, and pricing analysis
* `Dashboard.pbix` — Power BI report file featuring `Customer` and `Sales` views

## Tech Stack
* **Microsoft Excel** — Data cleaning, dimensional tables, Pivot Tables, and reporting layout
* **SQL Server (T-SQL)** — Joins, aggregations, `CASE` segmentation, CTEs, and window functions
* **Power BI Desktop** — Data modeling and interactive `Customer` and `Sales` dashboards
