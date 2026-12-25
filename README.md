# Working capital forecast

## Visual analysis

![Scenario analysis](scenario-chart.svg)

Fictional sales and cost assumptions. A longer collection cycle ties up additional cash.

[Calculation code](analysis.py)


Estimate cash tied up in receivables and inventory, net of supplier credit, for a fictional business.

## Run
Run python3 analysis.py. Compare a base collection cycle with a slower one.

## Method
Receivables equal annual sales times collection days divided by 365. Inventory and payables use annual cost of goods sold and their respective days. Net operating working capital equals receivables plus inventory minus payables.

## Limits
The steady state approximation excludes seasonality, taxes and financing. A longer collection period increases cash needs when sales are unchanged.

## Research interpretation

**Working view.** Slower collections can consume cash even when reported sales are unchanged.

**Evidence and calculation.** At fictional annual sales of 12m, a 15-day increase in collection time adds about 493,151 to steady-state working capital.

**Counterargument.** Seasonality, bad debts and supplier terms can change the actual financing need.

**Decision and monitoring.** Investigate aging receivables and customer concentration if collection days rise persistently.
