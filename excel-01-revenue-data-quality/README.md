# Healthcare Services Revenue & Data Quality Analysis

**Tool:** Excel | **Part of:** [Healthcare Analytics Portfolio](../)

An end-to-end data cleaning and reporting case study: raw healthcare service records with deliberately messy data are standardized, audited for quality issues, and rolled up into a KPI dashboard.

![Dashboard](images/dashboard.jpg)

## Objective

Analyze healthcare service revenue trends, identify duplicate-risk incidents, standardize inconsistent service categories, and evaluate overall data quality.

## The Data Problem

The raw dataset (25 January 2025 service records) was built to simulate real-world data entry problems: the same service logged under multiple names ("PT", "Physical Ther.", "Physical Therapy"), missing visit and revenue values, exact and partial duplicates, and inconsistent date formatting. Reported revenue could not be trusted until these issues were identified and flagged.

## Approach

A mapping table standardizes every raw service name to a clean category via XLOOKUP. Flag columns built with IF and COUNTIFS mark each record as Duplicate Risk, Missing Data, or OK — so nothing is silently deleted and the audit trail stays visible. SUMIFS-based KPIs and the dashboard are then built on the standardized fields.

## Key Findings

- Physical Therapy generated roughly 50% of total revenue — a concentration risk in a single service line.
- Occupational Therapy produced the highest revenue per visit on the lowest volume.
- 12 duplicate-risk groups were identified across 25 records; only 1 record was fully free of quality issues.
- Missing values in 4 records reduced reporting reliability, meaning headline revenue was likely overstated by double-counting.

## Excel Techniques

Excel Tables, structured references, XLOOKUP, IF, COUNTIFS, SUMIFS, flag-column auditing, KPI development, dashboard reporting, and in-workbook documentation.

![Documentation](images/documentation.jpg)

## Files

- [Healthcare_Data_Quality_Case_Study.xlsx](Healthcare_Data_Quality_Case_Study.xlsx) — final workbook (cleaning logic, flags, KPIs, dashboard, documentation)
- [data/Healthcare_Raw_Data.xlsx](data/Healthcare_Raw_Data.xlsx) — the raw synthetic dataset, included so the cleaning process is reproducible

**Related:** this case study was later [rebuilt in Power BI](../power-bi-healthcare-dq-dashboard/) with a Power Query cleaning pipeline and a KPI tie-out against this workbook.

*Data note: the dataset is synthetic, created for portfolio training. Quality issues were designed in deliberately so the cleaning and detection techniques could be demonstrated.*
