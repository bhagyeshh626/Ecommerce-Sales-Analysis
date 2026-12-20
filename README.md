# E-Commerce Sales Analysis Dashboard | Power BI

## Project Overview

This project presents an interactive Power BI dashboard for analyzing e-commerce sales, profitability, customer behavior and product performance across Indian cities. It transforms transaction-level CSV data into business insights through KPI cards, charts and bookmark-based navigation.

## Business Objectives

- Monitor overall sales, profit, orders, customers and quantity sold.
- Identify high-performing products, categories and customers.
- Compare sales and profitability across cities and customer segments.
- Analyze monthly sales performance and support data-driven decisions.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV dataset
- GitHub

## Dataset

The dataset contains **1,000 records and 16 columns**, covering January 1 to December 30, 2024.

| Fields | Description |
| --- | --- |
| OrderID, Date | Order identifier and transaction date |
| City, Country | Geographic information |
| Category, Product, Product_ID | Product information |
| Quantity, Price | Units and price |
| Revenue, Sales, Cost, Profit | Financial information |
| Customer_ID, Customer_Name, Segment | Customer information |

## Key Performance Indicators

The following values are calculated from the supplied CSV dataset.

| KPI | Value |
| --- | ---: |
| Total Sales | 6,157,482.00 |
| Total Profit | 1,799,287.64 |
| Total Orders | 1,000 |
| Total Customers | 300 |
| Total Quantity | 2,469 |
| Profit Margin | 29.22% |

## Dashboard Features

- KPI cards for total sales, profit, orders, customers and quantity.
- Monthly sales analysis using a column chart.
- Monthly sales record count and profit comparison using an area chart.
- City-wise sales and profit comparison.
- Product-wise and customer-wise sales analysis.
- Segment-wise profit distribution using a pie chart.
- Interactive bookmark buttons for Sales by Month, Sales by Category and Sales by Segment.

## Key DAX Measures

The following are reproducible DAX expressions for the dashboard KPIs.

```dax
Total Customer = DISTINCTCOUNT(ecommerce_data[Customer_ID])

Total Orders = DISTINCTCOUNT(ecommerce_data[OrderID])

Total Sales = SUM(ecommerce_data[Sales])

Total Quantity = SUM(ecommerce_data[Quantity])

Total Profit = SUM(ecommerce_data[Profit])
```

## Key Business Insights

- Clothing is the highest-sales category, generating 2,118,892 in sales.
- Phone is the highest-selling product by sales value, generating 837,621.
- Chennai leads city-wise sales with 1,425,707.
- The Consumer segment contributes the highest profit of 998,974.85.
- Overall profit margin is approximately 29.22%.

These insights are calculated from the provided dataset.

## Project Files

```text
E-Commerce-Sales-Analysis/
├── sales analysis.pbix
├── ecommerce_data...csv
└── README.md
```

## How to Run the Project

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open `sales analysis.pbix`.
4. If the data source path is unavailable, go to **Transform data > Data source settings > Change Source** and select `ecommerce_data...csv`.
5. Refresh the data and explore the dashboard using the navigation buttons.

## Skills Demonstrated

- Data analysis and visualization
- KPI reporting
- DAX calculations
- Sales and profitability analysis
- Interactive dashboard development
- Business insight generation

