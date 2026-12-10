# Coffee Shop Sales Analysis | Excel

![Coffee Shop Sales Dashboard](images/dashboard.png)

## Project Overview

This project explores six months of coffee shop sales data using Microsoft Excel. The main objective is to analyze sales performance, 
identify customer purchasing patterns, and extract meaningful business insights through data analysis and an interactive dashboard.

The analysis focuses on revenue trends, transaction patterns, product performance, and comparisons between store locations.


## Dataset

- **Dataset:** Coffee Shop Sales
- **Source:** [Maven Analytics – Coffee Shop Sales](https://mavenanalytics.io/data-playground/coffee-shop-sales)
- **Number of Records:** Approximately 149,117
- **Reporting Period:** January 1 – June 30
- **Currency:** EUR (€)
- **Store Locations:** 3

The dataset contains transaction-level sales information, including transaction dates and times, product details, quantities, prices, and store locations.

## Tools & Techniques

**Tool:**
- Microsoft Excel

**Techniques:**
- Data Preparation and Cleaning
- Calculated Columns
- Pivot Tables
- Pivot Charts
- Interactive Slicers
- Data Aggregation
- Time-Based Analysis
- Exploratory Data Analysis (EDA)

## Data Preparation

The dataset was prepared for analysis by creating additional calculated and derived columns, including:

- **Revenue:** Calculated using transaction quantity and unit price.
- **Month:** Extracted from the transaction date.
- **Month Name:** Used for monthly sales analysis.
- **Weekday:** Extracted from the transaction date.
- **Weekday Name:** Used to analyze transaction patterns by day.
- **Hour:** Extracted from the transaction time.

These additional fields enabled more detailed analysis of sales performance across different time periods, products, and store locations.

## Dashboard

An interactive Excel dashboard was developed to provide an overview of the coffee shop's sales performance.

The dashboard includes:

- **Total Revenue by Month:** Tracks monthly revenue trends.
- **Transactions by Day:** Identifies the busiest days of the week.
- **Transactions by Hour:** Highlights peak business hours.
- **Transactions by Product type:** Compares transaction volumes across product types.
- **Top 15 Products:** Ranks the best-selling products by transaction count, alongside their revenue.
- **Store Location Slicer:** Allows users to filter the dashboard and explore the performance of individual store locations.

## Key Business Insights

The analysis revealed the following findings:

1. **Highest Revenue Month:** June recorded the highest monthly revenue, generating **€166,487**.
2. **Busiest Day:** Friday recorded the highest number of transactions, with **21,701 transactions**.
3. **Peak Business Hour:** The highest transaction volume occurred at **10:00 AM**, with **18,545 transactions**.
4. **Best-Selling Product:** Brewed Chai Tea ranked first by transaction count, with **17,183 transactions** and **€77,082 in revenue**.
5. **Top-Performing Store:** Hell's Kitchen generated the highest total revenue among the three stores, with **€236,511**.

## Project Structure

- `Coffee_Shop_Sales.xlsx` – Excel workbook containing the dataset, Pivot Tables, and interactive dashboard.
- `dashboard.png` – Screenshot of the completed dashboard.

## Conclusion

This project demonstrates the use of Microsoft Excel for exploratory data analysis and business reporting.

By combining data preparation, Pivot Tables, charts, and interactive filtering, the dashboard provides an accessible overview of sales trends and business performance.

The analysis helped identify key revenue trends, peak transaction periods, popular products, and differences in store performance.

