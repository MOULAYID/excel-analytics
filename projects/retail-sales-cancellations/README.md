# Retail sales and cancellations

Which products and customer markets should a commercial manager investigate first for cancellation activity? This case study uses invoice lines from a UK-based online retailer from December 2010 through 9 December 2011.

[Download the Excel dashboard](dashboard/retail_sales.xlsx) · [Read the executed preprocessing notebook](notebooks/01_prepare_retail_data.ipynb)

![Excel dashboard showing all-market KPIs, monthly trends, and products ranked by cancellation value](preview/dashboard.png)

## Findings

- **£10.27M in gross merchandise sales and £478,724 in recorded cancellations** left £9.79M in net merchandise sales under the project's definitions. The cancellation value ratio was 4.66%.
- **SKU 23843 accounted for £168,470 in cancellations, or 35.2% of the total.** Its recorded gross and cancellation values were equal over the observation window. Review the underlying invoices before drawing a conclusion about the order or the product.
- **The UK accounted for 93.1% of recorded cancellation value.** The UK cancellation value ratio was 5.10%, compared with 2.16% outside the UK. Review the UK invoices first, while accounting for the difference in sales volume and product mix.

## Use the workbook

Open the XLSX in desktop Excel. Use the **Market** dropdown to switch among all markets, United Kingdom, and outside UK. The KPIs, monthly charts, and product ranking follow the selection. The **Prepared data** sheet contains filterable tables with the market-month figures, product rankings, country detail, and line audit.

The workbook ships with the analyzed snapshot embedded. December 2011 covers nine days and is marked with an asterisk in the charts.

## Metric definitions

| Metric | Definition |
| --- | --- |
| Gross sales | Positive-quantity merchandise lines on ordinary invoices with a positive unit price |
| Cancellation value | Absolute value of negative-quantity merchandise lines on C-prefixed invoices with a positive unit price |
| Net sales | Gross sales less cancellation value |
| Cancellation value ratio | Cancellation value divided by gross sales within the selected market and period |

The ratio compares monetary values posted during the window. It does not match cancellations to original sales or measure the proportion of orders returned. The merchandise filter uses a five-digit SKU with an optional alphabetic suffix as a proxy. The notebook keeps exact repeats and unassigned customer IDs, documents the rationale, and reconciles the signed values of included and excluded lines.

## Reproduce the analysis

From this project folder, use Python 3.11 or later:

```sh
python -m venv .venv
# Activate the environment before installing dependencies
python -m pip install -r requirements.txt
python -m jupyterlab notebooks/01_prepare_retail_data.ipynb
```

In JupyterLab, run all cells. The notebook downloads the public UCI ZIP into `data/raw/` if needed and writes the reconciled tables into `data/processed/`. The raw archive and generated files are Git-ignored.

To reload the same source snapshot in Excel, import the CSVs with **Data → From Text/CSV**, preserve SKU and month as text, and paste the resulting rows as values over the matching tables on **Prepared data**. The first data row is row 5. Keep the notebook's market and ranking order and use the original table sizes. The dashboard formulas reference this fixed snapshot layout.

| Export | Destination |
| --- | --- |
| `market_month.csv` | `MarketMonth`, starting at A5 |
| `ranked_products.csv` | `RankedProducts`, starting at E5 |
| `country_month.csv` | `CountryMonth`, starting at L5 |
| `line_audit.csv` | `LineAudit`, starting at Q5. Convert signed pence to GBP by dividing by 100. |

## Data credit

Daqing Chen (2015), [Online Retail](https://doi.org/10.24432/C5BW33), UCI Machine Learning Repository. The source data is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The workbook and notebook outputs include filtered, classified, rounded, and aggregated data from the source.
