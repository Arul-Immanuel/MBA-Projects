# Retail Sales & Customer Intelligence

An end-to-end retail sales analytics project using SQL Server and Power BI.

## Objectives

- Analyse overall sales revenue and order performance.
- Understand customer contribution and purchasing patterns.
- Compare product and category performance.
- Explore monthly revenue trends across the selected reporting years.

## Tools

- Microsoft SQL Server and SQL Server Management Studio (SSMS)
- Power BI Desktop
- DAX

## Data model

The SQL Server database is named `SalesAnalyticsDB` and contains four main tables:

- `DimCustomer`
- `DimProduct`
- `DimCalendar`
- `FactSales`

Analytical SQL views were created to support retail sales, monthly sales, category performance, top customers, product performance, customer contribution, and yearly sales growth.

## Power BI dashboard

The dashboard includes:

- Total Revenue
- Total Orders
- Total Customers
- Average Order Value
- Monthly Revenue Trend
- Top 10 Products
- Top 10 Customers
- Revenue by Product Category
- Year slicer

## Data transparency

The starter dataset is based on sample AdventureWorks-derived exports. For this portfolio demonstration, original date ranges were shifted to reporting years 2024 and 2025, and additional 2026 records were generated to extend the monthly trend. These 2026 records are simulated, and the year labels do not represent verified real-world sales from those years.

## Project files

The SQL scripts, Power BI report, theme, and dashboard screenshots will be added to their respective folders as they are prepared.

## Source

Starter project: [AsifRashid01/SalesAnalysis_SQL_PowerBI](https://github.com/AsifRashid01/SalesAnalysis_SQL_PowerBI)
