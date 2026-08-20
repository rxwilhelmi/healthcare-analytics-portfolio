# Scenario & Sensitivity Analysis

**Tool:** Excel | **Part of:** [Healthcare Analytics Portfolio](../)

A single-product business modeled under Base, Best, and Worst scenarios, with break-even thresholds quantified and profit sensitivity tested through What-If Analysis data tables.

![Dashboard](images/dashboard.jpg)

## Objective

Build a scenario model where every outcome is driven by four inputs — price per unit, units sold, variable cost per unit, and fixed costs — then quantify break-even behavior and test how profit responds to changes in price and volume.

## How the Model Works

Each scenario (Base / Best / Worst) is defined by its four drivers in an Excel Table. A data-validation dropdown switches the live scenario, with XLOOKUP and INDEX/MATCH pulling the active drivers into the model dynamically. One-way and two-way What-If Analysis data tables test profit across price and volume ranges independently of the scenario switch, and a tie-out check confirms the data tables agree with the model's own calculations.

## Key Findings

- Best case profit ($730) is 3.7× the base case ($200) on roughly 56% higher revenue — demonstrating operating leverage.
- The worst case produces a structural loss (−$140); break-even would require 2.75× projected volume.
- Break-even volume ranges from 26 to 220 units across scenarios, making volume assumptions the key model risk.
- Sensitivity tables independently confirm the base-case break-even at an $8 price and 50 units.

## Excel Techniques

Excel Tables, XLOOKUP, INDEX/MATCH, structured references, data validation (scenario switching), one-way and two-way What-If Analysis data tables, conditional formatting, model integrity tie-out checks, dashboard and KPI reporting, documentation.

![Documentation](images/documentation-top.jpg)

## Files

- [Scenario_and_Sensitivity_Analysis.xlsx](Scenario_and_Sensitivity_Analysis.xlsx) — final workbook

*Data note: all inputs are illustrative assumptions created for portfolio training. Scenario values were chosen to produce three economically distinct outcomes — a profitable base case, a high-leverage best case, and a structural-loss worst case — so break-even behavior could be demonstrated clearly.*
