# E-Commerce Sales Performance Dashboard

An interactive Excel dashboard analysing online sales across channels, categories, customer groups and Indian states (2022).

![Dashboard preview](images/ecommerce-sales-performance-dashboard.png)

## Objective
Find out what sells, who buys, where they are and which channels bring in the most sales.

## Key metrics
| Metric | Value |
|---|---|
| Order records | 31,047 |
| Unique order IDs | 28,471 |
| Total sales (Qty × Amount, all statuses) | ₹21.44M |
| Units sold | 31,237 |
| Delivered / Returned / Cancelled / Refunded | 28,641 / 1,045 / 844 / 517 |

## Key insights
- Women account for about 64% of sales.
- Amazon (35%), Myntra (23%) and Flipkart (22%) bring in about 80% of sales.
- "Set" is the top category (about 49% of sales), followed by "kurta".
- Maharashtra, Karnataka and Uttar Pradesh are the top three states.
- Adults (30–49) place about half of all orders.

## What is in the workbook
| Sheet | Purpose |
|---|---|
| unclean Data | Raw data |
| Clean Data | Standardised data with Age Group, Month, Sales and State columns |
| Pivot Table | Summaries behind the charts |
| Dashboard | KPI cards, charts and slicers (Month, Category) |

## Tools used
Microsoft Excel: data cleaning, formulas, PivotTables, PivotCharts and slicers.

## How to use
1. Download `dashboard/ecommerce-sales-performance-dashboard.xlsx`.
2. Open it in desktop Excel (2010 or later) and go to the **Dashboard** sheet.
3. Use the Month and Category slicers to filter.

## Notes
- Sales are calculated as `Qty × Amount` and include cancelled, returned and refunded orders. If `Amount` is already the line total, this overstates sales by about ₹0.26M.
