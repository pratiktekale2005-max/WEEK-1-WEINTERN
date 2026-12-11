# Week 1 Data Science Internship – Final Report

## Dataset overview
Raw dataset: 541,909 rows and 8 columns. Date range: 2010-12-01 08:26:00 to 2011-12-09 12:50:00.

## Cleaning
- Exact duplicates detected and removed: 5,268.
- Missing Description values: 1,454; replaced with `Unknown Product`.
- Missing CustomerID values: 135,080; retained as `-1` (unknown).
- InvoiceDate parsed as datetime; Revenue calculated as Quantity × UnitPrice.
- Raw workbook preserved in `data/raw/`; cleaned transactions saved separately.
- Completed-sales KPIs exclude cancellation invoices (InvoiceNo beginning with C), non-positive quantities/prices, and invalid dates. These rows remain in the cleaned transaction file.

## KPI summary
| KPI                 | Value                    |
|:--------------------|:-------------------------|
| Total Revenue       | £10,642,110.80           |
| Total Orders        | 19,960                   |
| Average Order Value | £533.17                  |
| Total Units Sold    | 5,572,420                |
| Top Category        | Not available in dataset |
| Top Revenue Product | DOTCOM POSTAGE           |

## Trends and insights
- Highest revenue month: **2011-11**.
- Highest revenue country: **United Kingdom**.
- Top revenue product: **DOTCOM POSTAGE**.
- Revenue is concentrated in the leading countries; see the country bar chart.
- Monthly revenue varies across the observed period; see the monthly trend chart.
- CustomerID is missing on many rows, so customer-level conclusions must be treated cautiously.

## Visualizations
Bar chart: revenue by country. Line chart: monthly revenue. Pie chart: order share among the six countries with the most orders. Dashboard: KPI cards and these charts.

## Limitations
The dataset has no product category, payment mode, delivery status, or city columns. Country is used for geographic analysis. Currency is GBP. The pie chart represents country order share, not payment mode.

## Recommendations
Improve customer ID completeness; add category, city, payment mode and delivery status fields in future data collection; monitor cancellations and returns separately; investigate monthly peaks before assigning causes.
