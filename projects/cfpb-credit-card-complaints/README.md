# CFPB credit card complaints

Which issues should a compliance analyst review first? This case study compares two complete calendar years of published consumer complaints for general-purpose credit cards and charge cards. It compares both the number of complaints and each issue’s share of the product total.

[Download the Excel dashboard](dashboard/cfpb_credit_card_complaints.xlsx) · [Read the executed preprocessing notebook](notebooks/01_prepare_credit_card_complaints.ipynb)

![Excel dashboard with an issue selector, monthly complaints for 2024 and 2025, and issues ranked by share gain](preview/dashboard.png)

## Findings

- **Published complaints rose 18.8%**, from 67,799 in 2024 to 80,545 in 2025.
- **Purchases shown on statements are the first issue to review.** This category rose from 13,036 to 18,013 complaints, and its share climbed from 19.2% to 22.4%. It had both the highest 2025 volume and the largest share gain, at **3.14 percentage points**.
- **Account closures are a second review priority.** Complaints rose from 3,608 to 5,343, and their share increased by 1.31 percentage points. The all-issue timely-response rate was 99.6% in 2025, using 80,545 explicit Yes/No flags as the denominator.

## Use the workbook

Open the XLSX in desktop Excel. Select an issue to update the yearly counts, monthly trend, change in issue share, and 2025 timely-response rate. The table to the right keeps the all-issue ranking visible so you can select a topic and compare it with other review candidates. The **Prepared data** sheet contains the annual and monthly counts, response denominators, and issue comparisons.

| Measure | Definition |
| --- | --- |
| Complaints | Unique published complaint IDs for the selected scope and date received |
| Issue share | Complaints for the issue divided by all included complaints in the same year |
| Change in issue share | 2025 share minus 2024 share, expressed in percentage points |
| Timely-response rate | Explicit Yes flags divided by records with an explicit Yes or No flag |
| Review ranking | Largest positive change in issue share among labels with at least 100 complaints in either year |

Published complaint counts reflect the database’s coverage and how consumers submit and categorize complaints. Neither an issue’s share nor its growth measures industry incidence. The timely-response flag measures response timing and does not establish whether the underlying issue was resolved. See the [CFPB database notes](https://www.consumerfinance.gov/data-research/consumer-complaints/) and [field definitions](https://www.consumerfinance.gov/complaint/data-use/).

## Reproduce the analysis

From this project folder, use Python 3.11 or later:

```sh
python -m venv .venv
# Activate the environment before installing dependencies
python -m pip install -r requirements.txt
python -m jupyterlab notebooks/01_prepare_credit_card_complaints.ipynb
```

Run all cells in JupyterLab. The notebook downloads the official CSV ZIP when absent and reads it in chunks. The archive used here was cached on **13 December 2026** and was about **378 MB**. The notebook records its SHA-256 fingerprint, exact product and sub-product labels, date checks, complaint-ID audit, and reconciliations. The CFPB updates the database, so a newer download can produce different historical counts.

The workbook embeds aggregate data from this snapshot. On **Prepared data**, the notebook’s `monthly.csv`, `annual.csv`, and `issue_comparison.csv` correspond to **MonthlyIssues**, **AnnualIssues**, and **IssueComparison**. For a data reload, keep the same issue labels, row counts, and order. The workbook uses fixed ranges for this case study.

## Source

Consumer Financial Protection Bureau, [Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/). The source is filtered by date received to 1 January 2024 through 31 December 2025, with the exact product `Credit card` and sub-product `General-purpose credit card or charge card`. The GitHub project publishes aggregate analysis and excludes complaint-level records.
