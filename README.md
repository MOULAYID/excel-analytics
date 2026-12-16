# Excel analytics

Three Excel case studies show how source data becomes a dashboard for a specific business decision. Each project includes a workbook, a preview, and a Python notebook with the preparation and reconciliation steps.

## Explore a case study

Open a dashboard preview from the table, then download the workbook to use its filters in Excel. The accompanying notebook explains upstream cleaning and metric definitions. The findings below apply to each study’s documented source and time period.

- **Retail:** One SKU accounted for **35.2%** of recorded cancellation value across 541,909 source invoice lines.
- **NYC taxi:** I analyzed **9.55 million pickups** to identify the busiest zones and hours for a fleet coverage pilot.
- **CFPB credit cards:** Complaints about purchases shown on statements rose from **13,036 to 18,013** between 2024 and 2025, the largest gain in complaint share at **3.14 percentage points**.

Each case study includes an interactive Excel workbook and an executed Python notebook that documents how I cleaned the source data, defined the metrics, and reconciled the dashboard totals.

| Project | Business decision | Explore |
| --- | --- | --- |
| [Retail sales and cancellations](projects/retail-sales-cancellations/) | Prioritize products and markets for a cancellation review using 541,909 source invoice lines. | [Preview](projects/retail-sales-cancellations/preview/dashboard.png) · [Excel dashboard](projects/retail-sales-cancellations/dashboard/retail_sales.xlsx) · [Notebook](projects/retail-sales-cancellations/notebooks/01_prepare_retail_data.ipynb) |
| [NYC yellow taxi pickups](projects/nyc-taxi-pickups/) | Identify candidate pickup zones and hours for a fleet coverage pilot using 9.55 million recorded pickups. | [Preview](projects/nyc-taxi-pickups/preview/dashboard.png) · [Excel dashboard](projects/nyc-taxi-pickups/dashboard/nyc_taxi_pickups.xlsx) · [Notebook](projects/nyc-taxi-pickups/notebooks/01_prepare_taxi_pickups.ipynb) |
| [CFPB credit card complaints](projects/cfpb-credit-card-complaints/) | Prioritize issues for compliance review by comparing volume and share across 148,344 complaints. | [Preview](projects/cfpb-credit-card-complaints/preview/dashboard.png) · [Excel dashboard](projects/cfpb-credit-card-complaints/dashboard/cfpb_credit_card_complaints.xlsx) · [Notebook](projects/cfpb-credit-card-complaints/notebooks/01_prepare_credit_card_complaints.ipynb) |
