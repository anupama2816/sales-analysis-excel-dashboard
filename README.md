# Sales Analysis Dashboard in Excel

An interactive 2-page sales dashboard built in Microsoft Excel using a multi-table data model, PivotTables, PivotCharts and slicers. This is my first independent Excel project.

## Dashboard Preview

### Page 1: Sales Overview
![Sales Overview](sales-analysis-excel-dashboard/screenshots/sales-overview.png)

### Page 2: Product & Customer Analysis
![Product and Customer Analysis](sales-analysis-excel-dashboard/screenshots/product-customer-analysis.png)

## Project Overview

I analysed two years of order data (January 2024 to December 2025, 600 orders) across products, customers, locations and sales representatives. The goal was to turn raw tables into a dashboard that answers questions such as:

- How are sales, cost and profit performing overall?
- How do sales change month to month?
- Which sales reps, regions and payment methods bring in the most?
- Which products and cities lead on sales and quantity?
- How satisfied are customers, and how many orders are returned?

## Key Figures

| Metric | Value |
|---|---|
| Total Sales | ₹1,05,15,239 |
| Total Cost | ₹81,05,783 |
| Total Profit | ₹24,09,456 |
| Profit Margin | 22.91% |
| Total Quantity Sold | 1,520 |
| Total Orders | 600 |
| Average Customer Rating | 3.64 |
| Return Rate | 6.83% |

## Dashboard Contents

**Page 1: Sales Overview**
- KPI cards: Total Sales, Total Cost, Total Profit, Total Quantity
- Monthly sales trend (line chart)
- Sales by sales rep (bar chart)
- Profit by region and payment method (stacked column)
- Profit by rep and product category (stacked column)

**Page 2: Product & Customer Analysis**
- KPI cards: Total Orders, Average Rating, Return Rate, Profit Margin
- Top 10 products: sales vs profit (bar chart)
- Top 10 cities by quantity (column chart)
- Average rating by category (column chart)
- Returns by shipping mode (doughnut chart)

Slicers for Region, Category and Year filter the charts.

## Dataset

Source file: `data/Sales_Dataset_Multi_Table.xlsx`, with 5 related tables:

| Table | Description |
|---|---|
| Orders | Order date, quantity, price, discount, sales, cost, profit, payment method, shipping mode, rating, returned |
| Customers | Customer details |
| Products | Product and category details |
| Locations | City and region details |
| Sales Reps | Sales representative details |

## What I Did

1. Loaded the 5 tables into the Excel **Data Model** and created relationships between them
2. Added calculated columns to the Orders table: Total Cost, Year, Month, Returned Flag
3. Built 8 **PivotTables** and 8 **PivotCharts**
4. Computed Return Rate and Profit Margin with formulas
5. Designed 2 dashboard pages with KPI cards, charts and slicers
6. Applied sorting and Top 10 filters for clearer charts

## Tools Used

- Microsoft Excel 2013 (Data Model, PivotTables, PivotCharts, Slicers)
- Excel formulas: `SUM`, `IF`, `YEAR`, `TEXT`

## Repository Structure

```
sales-analysis-excel-dashboard/
├── data/
│   └── Sales_Dataset_Multi_Table.xlsx   # raw multi-table dataset
├── screenshots/
│   ├── sales-overview.png
│   └── product-customer-analysis.png
├── sales_project.xlsx                   # final dashboard workbook
└── README.md
```

## How to Use

1. Download `sales_project.xlsx`
2. Open it in Microsoft Excel (2013 or later)
3. Go to the dashboard sheets and use the slicers to filter the charts

## Future Improvements

- Link the KPI cards directly to the PivotTables so they update with slicer selections
- Add a customer-level analysis page
- Rebuild the dashboard in Power BI

## Author

**[Anupama MM]**
[www.linkedin.com/in/anupama-mm]
