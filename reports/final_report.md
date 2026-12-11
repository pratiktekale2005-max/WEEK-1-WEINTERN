# Week 1 — E-commerce Data Cleaning and Sales Analysis

## Executive summary

The analysis reviews the Online Retail workbook, removes exact duplicate records, documents missing-value and validation handling, and calculates completed-sales KPIs. The cleaned transaction data and all visual outputs are reproducible from [`week1_analysis.ipynb`](../notebooks/week1_analysis.ipynb).

## Dataset overview

The raw workbook ([`Online Retail.xlsx`](../data/raw/Online%20Retail.xlsx)) contains **541,909 rows and 8 columns**, spanning **2010-12-01 08:26 to 2011-12-09 12:50**. Fields cover invoice, stock code, description, quantity, date, unit price, customer ID, and country. Currency is GBP.

The data has no product category, city, payment method, or delivery-status field. These attributes are not estimated or inferred.

## Cleaning and validation

- Removed **5,268 exact duplicate rows**, leaving **536,641** rows in the cleaned file.
- The raw file had **1,454** missing descriptions and **135,080** missing customer IDs. Descriptions are filled as `Unknown Product`; missing IDs are represented by `-1` (unknown). After duplicate removal, **135,037** rows have the unknown-ID sentinel.
- Trimmed text fields, parsed invoice dates, converted quantity and unit price to numeric values, and calculated row revenue as quantity × unit price.
- Retained cancellations, non-positive quantities/prices, and invalid values in the cleaned file so they can be reviewed. Completed-sales KPIs exclude cancellation invoices (invoice number starts with `C`), non-positive quantity or unit price, and invalid dates/numerics.
- A row can meet more than one exclusion condition, so exclusion counts must not be added together.
- The notebook saves the full metric/decision log to [`data_cleaning_summary.csv`](data_cleaning_summary.csv).

## KPI definitions and results

| KPI | Definition | Result |
|---|---|---:|
| Total revenue | Sum of quantity × unit price for eligible completed-sales rows | £10,642,110.80 |
| Total orders | Distinct invoice numbers among eligible rows | 19,960 |
| Average order value | Total revenue ÷ total orders | £533.17 |
| Total units sold | Sum of positive quantities among eligible rows | 5,572,420 |
| Top category | Not available; the source has no category field | Not available |
| Top revenue description | Description with the highest summed row revenue | DOTCOM POSTAGE |

The KPI table is saved at [`kpi_summary.csv`](kpi_summary.csv). DOTCOM POSTAGE is a line-item description and should not be interpreted as the top merchandise product without further classification.

## Findings and interpretation

1. **Geographic concentration:** United Kingdom transactions account for **84.6% of completed-sales revenue** and **90.3% of completed-sales orders**. This points to a strong UK concentration in this dataset; it does not explain why that concentration exists.
2. **Monthly trend:** **November 2011** is the highest-revenue observed month at **£1,503,866.78**. The final month is incomplete because the dataset ends on December 9, so it should not be compared as a full month.
3. **Customer-data limitation:** 25.2% of cleaned transaction rows have no customer ID. Customer-level retention or repeat-purchase conclusions would therefore be incomplete.
4. **Product-data limitation:** the top revenue description is a postage line item, and category is absent. Product/category performance claims need validated product classifications.

## Visual outputs

- [Revenue by country](../outputs/charts/revenue_by_country.png) — top 10 countries by completed-sales revenue.
- [Monthly sales trend](../outputs/charts/monthly_sales_trend.png) — monthly completed-sales revenue; December 2011 is partial.
- [Order share by top countries](../outputs/charts/order_share_top_countries.png) — share is calculated within the six countries with the most completed-sales orders, not across every country.
- [Sales dashboard mockup](../outputs/dashboard/sales_dashboard.png) — KPI cards plus the country, monthly, and order-share views.

## Recommendations

- Improve customer-ID capture and quantify unknown IDs in future reporting before relying on repeat-customer metrics.
- Investigate the drivers of the November peak using additional context; the trend alone does not establish a cause.
- Separate postage and other non-merchandise line items from product-performance reporting.
- Add and validate product category, city, payment, and delivery fields if those analyses are business priorities.
- Monitor cancellations, returns, and other non-positive rows separately rather than silently deleting them.

## Reproducibility

Install dependencies with `python -m pip install -r requirements.txt`, open [`week1_analysis.ipynb`](../notebooks/week1_analysis.ipynb), and run all cells from top to bottom. The notebook regenerates the cleaned dataset, cleaning summary, KPI table, charts, and dashboard.

## Author and project

- **Author:** Pratik Tekale
- **GitHub:** [@pratiktekale2005-max](https://github.com/pratiktekale2005-max)
- **Repository:** [WEEK-1-WEINTERN](https://github.com/pratiktekale2005-max/WEEK-1-WEINTERN)
