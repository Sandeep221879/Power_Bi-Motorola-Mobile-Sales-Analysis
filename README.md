# Motorola Mobile Sales Analysis | Power BI

## Project Overview

This project analyses Motorola mobile sales data using Power BI. It presents sales performance through an interactive dashboard and a second report page focused on business insights.

The report is designed to help users explore sales by year, month, brand and mobile model, and review revenue trends, product performance and other sales metrics.

## Project Objectives

- Analyse overall sales revenue, units sold and transactions.
- Track monthly and yearly sales performance.
- Compare performance across mobile brands and models.
- Review month-over-month sales movement.
- Present key findings in a separate business-insights report page.

## Tools Used

- **Power BI Desktop** — data modelling, DAX calculations and interactive report development.
- **Microsoft Excel** — source dataset.
- **DAX** — calculated columns and measures.
- **GitHub** — project versioning and portfolio presentation.

## Dashboard Pages

### 1. Sales Dashboard

The first page provides an interactive overview of mobile sales performance, including key performance indicators and sales breakdowns.

![Sales Dashboard](Screenshots/Sales_Dashboard.png)

### 2. Business Insights and Performance

The second page presents KPI summaries and business observations. Slicers allow the report to be explored by year, month, brand and mobile model.

![Business Insights and Performance](Screenshots/Business_Insights.png)

## Key Business Insights

- **Annual revenue:** Revenue was approximately ₹262M in 2022 and ₹253M in 2023, a decline of about 3%.
- **2024 coverage:** Recorded revenue was approximately ₹195M through 8 October 2024. This is a partial year and should not be compared directly with complete years.
- **Brand performance:** Apple and Samsung recorded approximately ₹162M and ₹160M in revenue respectively. Revenue was relatively balanced across the five brands.
- **Comparable period:** Revenue from January to September was approximately ₹190M in 2023 and ₹189M in 2024, a decrease of about 1%.
- **Data coverage:** The available 2021 records begin in October; therefore, the year does not contain a full twelve months of sales data.

These findings describe patterns in the available dataset. They do not establish the causes behind changes in sales.

## Data Model

The report uses a sales fact table and a custom date table to support time-based analysis.

![Data Model](Screenshots/Data_Model.png)

## DAX Documentation

The project includes the DAX calculated columns and measures used in the report:

- `Documentation/DAX_Measures.md`

The documentation covers 4 calculated columns and 7 measures.

## Repository Structure

```text
Motorola-Mobile-Sales-Analysis/
│
├── Dashboard/
│   └── BI DASHBOARD.pbix
│
├── Dataset/
│   └── Day - 30 - Mobile Sales Data.xlsx
│
├── Screenshots/
│   ├── Sales_Dashboard.png
│   ├── Business_Insights.png
│   ├── Data_Model.png
│   └── Custom_Date_Table.png
│
├── Documentation/
│   └── DAX_Measures.md
│
└── README.md
```

## How to Use

1. Download the `.pbix` file from the `Dashboard` folder.
2. Open it using Power BI Desktop.
3. If Power BI requests the source file, point the data source to the Excel file in the `Dataset` folder.
4. Refresh the data if required.
5. Use the report slicers to explore the data by year, month, brand and mobile model.

## Project Files

| File | Description |
|---|---|
| `BI DASHBOARD.pbix` | Power BI report |
| `Day - 30 - Mobile Sales Data.xlsx` | Source sales dataset |
| `DAX_Measures.md` | DAX calculated columns and measures |
| `Screenshots/` | Dashboard and model screenshots |

---

**Project:** Motorola Mobile Sales Analysis  
**Primary tool:** Power BI Desktop
