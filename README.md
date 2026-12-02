# Retail Sales Data Preprocessing & Trend Analysis

An end-to-end data cleaning, SQL aggregation, and visual reporting pipeline built on the Superstore retail sales dataset (2015–2018).

## Overview
This project connects **Excel**, **Python**, and **SQL** into a reproducible workflow to audit retail order records, engineer time and fulfillment metrics, run structured business aggregations, and export clean summary tables and visual charts.

## Dataset
- **Source Workbook:** `Superstore Dataset.xlsx`
- **Valid Records:** 4,922 retail order rows spanning **January 2015 – December 2018**
- **Key Fields:** `Order ID`, `Order Date`, `Ship Date`, `Ship Mode`, `Customer Segment`, `Region`, `Category`, `Sub-Category`, `Sales`

## Workflow
1. **Excel Ingestion & Validation (Python / Pandas):**
   - Loaded order records from Excel, verified schema consistency, and filtered out non-order summary/null rows to prevent double-counting.
   - Standardized date columns (`Order Date`, `Ship Date`) and engineered `Order_Year` and `Ship_Days` (`Ship Date - Order Date`).
2. **SQL Aggregation (SQLite):**
   - Loaded the cleaned dataset into a relational table (`superstore_orders`) and ran SQL `GROUP BY` queries to evaluate overall KPIs, yearly revenue growth, regional and category sales, top sub-categories, and shipping mode performance.
3. **Reporting & Visualization (Excel & Matplotlib):**
   - Exported the cleaned records and all SQL summary outputs into a multi-sheet workbook (`Superstore_Connected_Report.xlsx`).
   - Generated a 4-panel visual overview (`superstore_overview.png`) covering yearly sales trends, category performance, regional distribution, and average shipping duration.

## Key Findings
- **Total Sales:** **$1,082,910.82** across 4,922 valid order rows (mean order row: **$220.01**, median: **$51.65**).
- **Yearly Growth:** Annual sales grew **71.01%** from 2015 ($205,362.72) to 2018 ($351,186.24), including **13.17%** growth from 2017 to 2018.
- **Top Categories & Regions:** **Technology** ($378,204.58) led category revenue, while **West** ($325,811.33) and **East** ($325,375.08) led regional performance.
- **Shipping Turnaround:** Average fulfillment time was **3.96 days** (median **4 days**), with **Standard Class** accounting for the majority of order volume.

## Repository Files
- `Superstore_Sales_Analysis.ipynb` — Google Colab notebook containing the full Python, SQL, Excel export, and visualization pipeline
- `Superstore Dataset.xlsx` — Input Excel dataset
- `Superstore_Connected_Report.xlsx` — Exported multi-tab Excel report with cleaned orders and SQL summary tables
- `superstore_overview.png` — 4-chart summary dashboard of sales and shipping metrics

## Tools Used
- **Python:** Pandas, SQLite3, Matplotlib, OpenPyXL
- **SQL:** Aggregations (`SUM`, `AVG`, `COUNT`), `GROUP BY`, `ORDER BY`
- **Excel:** Pivot summaries and multi-sheet reporting
