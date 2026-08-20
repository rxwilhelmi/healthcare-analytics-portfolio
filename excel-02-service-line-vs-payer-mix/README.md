# Healthcare Services Financial Projection Model — Service Line vs. Payer Mix

**Tool:** Excel | **Part of:** [Healthcare Analytics Portfolio](../)

A 6-month driver-based revenue and capacity model for a small outpatient practice, projected through two analytical lenses — what the practice *charges* (service line mix) versus what it actually *collects* (payer reimbursement mix).

![Dashboard](images/dashboard.jpg)

## Objective

Model revenue under both lenses to support capacity planning and service diversification decisions, and make the charge-vs.-reimbursement gap explicit rather than hiding it in a blended number.

## How the Model Works

All inputs live on a Drivers sheet: 1,000 starting patients growing 10% per month (compounding), 1.4 visits per patient, and a capacity ceiling of 2,000 visits per month (5 providers × 20 visits/day × 20 working days) enforced with MIN-based constraint formulas. Two parallel model sheets convert the same visit volumes into revenue at a $155 blended service-line rate (Primary $100 / Secondary $150 / Procedures $300) and a $117 weighted payer rate (Medicare $100 / Private $150 / Self-Pay $70, weighted by SUMPRODUCT). Validation check columns confirm every split reconciles back to totals, and a comparison sheet interprets the gap between the two lenses.

## Key Findings

- Service Line revenue ($155/visit) exceeds Payer Mix revenue ($117/visit) by $38/visit — the difference between clinical charge rates and actual reimbursement.
- Procedures drives a disproportionate share of total profit, creating concentration risk; expanding Primary and Secondary capacity would diversify it.
- Capacity is fully utilized from May onward, capping revenue at the 2,000-visit ceiling and producing lost revenue every subsequent month.
- At the $117 weighted reimbursement rate, the Payer Mix model loses money in every period — volume increases or staffing reductions are required to reach breakeven.

## Workbook Structure

| Sheet | Purpose |
|-------|---------|
| Drivers | Assumptions and drivers for all model inputs |
| Model – Service Line | Revenue and profit projections by service line |
| Model – Payer Mix | Revenue and profit projections by payer source |
| Model Comparison | Side-by-side comparison and interpretation of both lenses |
| Dashboard | Executive dashboard with KPIs and strategic insights |
| Cover | Project overview, objectives, and key findings |
| Documentation | Reference guide for all fields, KPIs, and assumptions |

## Excel Techniques

Driver-based assumptions with compounding growth logic, MIN-based capacity constraints, SUMPRODUCT weighted-rate calculations, validation/reconciliation check columns, named ranges and structured references, KPI cards, and a linked documentation sheet.

![Documentation](images/documentation-top.jpg)

## Files

- [Healthcare_Financial_Model_Service_Line_vs_Payer_Mix.xlsx](Healthcare_Financial_Model_Service_Line_vs_Payer_Mix.xlsx) — final workbook

*Data note: all figures are illustrative values constructed for portfolio demonstration. No real patient, clinical, or organizational financial data was used, and the model does not represent any specific organization.*
