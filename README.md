# Data Science Internship – Week 1
E-commerce data cleaning, sales KPI analysis and visualization.

## Tools
Python, Pandas, Matplotlib, Jupyter, openpyxl.

## Structure
- `data/raw/`: original workbook
- `data/cleaned/`: cleaned transaction CSV
- `notebooks/`: executable analysis notebook
- `outputs/charts/`: bar, line and pie charts
- `outputs/dashboard/`: dashboard image
- `reports/`: final report and KPI table

## Run
Install: `pip install -r requirements.txt`
Open `notebooks/week1_analysis.ipynb` and run all cells.

## Dataset limitations
No product category, payment mode, city or delivery status fields are present. Country is used for geographic analysis. Cancellations and non-positive sales are excluded from completed-sales KPIs but retained in the cleaned dataset.
