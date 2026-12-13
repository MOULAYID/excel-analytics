# NYC yellow taxi pickups

Where and when should a fleet planner test additional pickup coverage? This dashboard uses January–March 2024 yellow taxi trip records to show where recorded pickup activity was concentrated and when it peaked.

[Download the Excel dashboard](dashboard/nyc_taxi_pickups.xlsx) · [Read the executed preprocessing notebook](notebooks/01_prepare_taxi_pickups.ipynb)

![NYC yellow taxi dashboard with a geography selector, weekday-hour heatmap, monthly trend, and top pickup zones](preview/dashboard.png)

## Findings

- **Manhattan accounted for 89.6% of 9,551,873 included pickups.** Midtown Center ranked first among NYC taxi zones with 453,748 pickups. JFK Airport ranked third overall and first in Queens, with 429,579 pickups.
- **Thursday at 6 p.m. was the busiest citywide hour on average**, with about 9,286 pickups per Thursday. Use the borough filter before transferring that pattern to a specific operating area.
- **March averaged 115,531 pickups per calendar day**, up 11.4% from February. The daily average accounts for the different number of days in each month.

Midtown Center and Thursday evenings are candidates for a coverage pilot. Those two figures come from different views. Check the zone-by-hour breakdown and available supply before assigning vehicles to that specific combination.

## Use the workbook

Open the XLSX in desktop Excel and select a borough from the **Geography** dropdown. The dashboard updates its pickup totals, monthly chart, weekday-hour heatmap, and zone ranking. Darker heatmap cells indicate busier hours within the current selection. The **Other / unknown** selection contains pickups that the zone lookup places outside the five boroughs or cannot map. It has no NYC zone ranking.

| Measure | Definition |
| --- | --- |
| Recorded pickups | Included yellow taxi trip records grouped by pickup time and location |
| Average pickups per day | Pickups divided by calendar days in the selected month or quarter |
| Weekday-hour average | Pickups in a weekday-hour slot divided by the number of dates of that weekday in the quarter |
| Share of all pickups | Selected geography's pickups divided by all included pickups in the quarter |

Recorded pickups reflect completed activity and depend on rider behavior, vehicle supply, and data coverage. The TLC files provide no measure of unserved riders or available vehicles. The notebook uses the local clock labels in the source files, including the spring daylight-saving transition.

## Reproduce the analysis

From this project folder, use Python 3.11 or later:

```sh
python -m venv .venv
# Activate the environment before installing dependencies
python -m pip install -r requirements.txt
python -m jupyterlab notebooks/01_prepare_taxi_pickups.ipynb
```

Run all cells in JupyterLab. DuckDB reads three columns from the three official Parquet partitions, audits the records excluded by each rule, validates the zone join, and exports small aggregates to `data/processed/`. The raw source and generated tables stay local. The committed workbook embeds the prepared snapshot.

To reload this fixed Q1 2024 snapshot, import the CSVs with **Data → From Text/CSV**, preserve month keys as text, and paste the data rows as values over the corresponding ranges on **Prepared data**. Keep the notebook's row order and table sizes so the workbook formulas continue to address the correct rows.

| Export | Destination |
| --- | --- |
| `hours.csv` | `PickupHours`, starting at A5 |
| `monthly.csv` | `PickupMonths`, starting at K5 |
| `rankings.csv` | `PickupZones`, starting at P5 |
| `audit.csv` | `TripAudit`, starting at W5 |
| `weekday_days.csv` | `WeekdayDays`, starting at W20 |

## Data credit

New York City Taxi & Limousine Commission, [TLC Trip Record Data and Taxi Zone Lookup](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page). The dashboard uses the January, February, and March 2024 **Yellow Taxi Trip Records** and the official taxi zone lookup. TLC notes that data providers submit the trip records and makes no representation as to their accuracy.
