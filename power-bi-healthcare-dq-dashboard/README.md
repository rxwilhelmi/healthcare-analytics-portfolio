# Healthcare Data Quality Dashboard (Power BI)

**Tool:** Power BI | **Part of:** [Healthcare Analytics Portfolio](../)

A rebuild of my [Excel data quality case study](../excel-01-revenue-data-quality/) in Power BI — the same messy healthcare service records, but cleaned in Power Query, measured in DAX, and reported through a two-page interactive dashboard. Every headline number is validated against the original Excel workbook.

![Executive Summary page](images/executive-summary.jpg)

## Objective

Take a dataset with known quality problems — inconsistent service names, duplicate-risk records, missing values — and rebuild the full cleaning-to-reporting pipeline in Power BI, demonstrating that the Excel analysis translates: same data, same answers, new tool.

## Report Pages

**Executive Summary** — headline KPIs (Total Revenue $24.7K, 228 visits, $108.33 revenue per visit), revenue by service line, daily revenue vs. visit volatility, revenue per visit by service, and a flagged-records table showing original vs. standardized service names. Interactive service and date slicers filter the whole page.

**Data Quality Assessment** — the reliability story: only 1 of 25 records (4%) is free of quality issues, 12 duplicate groups span every service line, and 4 records are missing required values — meaning reported revenue is likely overstated by double-counting.

![Data Quality page](images/data-quality.jpg)

## How It Was Built

The cleaning happens in Power Query across three queries (Services, a service-name mapping table, and duplicate groups). The applied steps standardize service names by merging against the mapping table, flag missing values, build a duplicate key and join group counts to flag duplicate-risk records, and add row numbers for an audit trail — no records are deleted, so the "before" is always visible next to the "after". KPIs are DAX measures built on the cleaned fields.

![Power Query applied steps](images/applied-steps.jpg)

## Validation — KPI Tie-Out

Before trusting the dashboard, every KPI was tied out against the Excel source workbook: total revenue, visits, record count, revenue per visit, missing-data and duplicate counts, and the revenue split by service line all reconcile exactly (Physical Therapy 50.2%, Speech 26.7%, Occupational 23.1% — $24,700 total).

![KPI tie-out vs. Excel source](images/kpi-tie-out.jpg)

## Key Insights

- **Concentration risk** — Physical Therapy drives 50% of revenue ($12,400 of $24,700). One service line, half the business.
- **Yield opportunity** — Occupational Therapy earns $139 per visit, the highest of the three, on the lowest volume.
- **Reliability gap** — 24 of 25 records sit inside a duplicate pair and 4 are missing required values; reported revenue is likely overstated.

## Files

- `Healthcare_DQ_Dashboard.pbix` — the Power BI report file (open with the free [Power BI Desktop](https://powerbi.microsoft.com/desktop/))
- Source data: [the raw dataset](../excel-01-revenue-data-quality/data/Healthcare_Raw_Data.xlsx) from the Excel case study

*Data note: the dataset is synthetic, created for portfolio training, with quality issues designed in deliberately.*
