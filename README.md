# Automated Data Pipeline & KPI Dashboard

This project demonstrates an end-to-end data analytics workflow using Python, SQL, and dashboard-ready KPI outputs.

## Project Goal

Build an automated pipeline that ingests raw operations order data, cleans and transforms it, calculates KPI metrics, and generates output files for Tableau or Power BI dashboards.

## Tech Stack

- Python
- Pandas
- SQL
- Tableau / Power BI-ready output
- CSV-based sample dataset

## Folder Structure

```text
automated_data_pipeline_kpi_dashboard/
├── data/
│   ├── raw/
│   │   └── operations_orders.csv
│   └── processed/
├── dashboard/
│   └── dashboard_notes.md
├── docs/
│   └── video_walkthrough_script.md
├── sql/
│   └── kpi_summary.sql
├── src/
│   └── etl_pipeline.py
├── requirements.txt
└── README.md
```

## KPIs Calculated

- Total Orders
- Total Units Ordered
- Total Units Shipped
- Total Revenue
- Total Profit
- Average Delivery Days
- Fulfillment Rate
- Delay Rate

## How to Run

```bash
pip install -r requirements.txt
python src/etl_pipeline.py
```

## Output Files

After running the pipeline, the following files are created:

```text
data/processed/operations_kpi_clean.csv
data/processed/kpi_summary_by_cm.csv
```

## Dashboard Usage

Connect Tableau or Power BI to the processed CSV files and create:

- KPI cards for revenue, profit, fulfillment rate, and delay rate
- Bar chart for revenue by CM site
- Matrix view by CM site
- Monthly revenue/profit trend chart

## Video Walkthrough

Use `docs/video_walkthrough_script.md` to record a 5–10 minute explanation of the project, folder structure, ETL logic, SQL logic, and dashboard output.
