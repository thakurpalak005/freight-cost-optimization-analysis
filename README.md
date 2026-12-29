# Freight Cost Optimization & Shipment Mode Analysis

An Excel-based Freight Calculator that recommends the most cost-effective shipment
mode (Road, Rail, Air or Courier) for each outbound shipment, with a dashboard
summarising cost and savings.

Built as part of a Data Analytics Internship (June–July 2026) in a supply chain
setting.

> **Note:** All shipment records and freight rates in this repository are
> illustrative sample data created to demonstrate the method. They are not real
> company data.

## Problem
Choosing a dispatch mode by habit can raise freight cost, or pick a mode too slow
for urgent orders. This project makes that choice rule-based and repeatable.

## How it works
1. **Rate Card:** base rate, per-kg rate, per-km rate, weight limits and a
   fast-transit distance limit for each mode.
2. **Shipment Data:** 40 sample shipments (weight, distance, urgency).
3. **Freight Calculator:** costs every shipment on all four modes, then applies two
   rules:
   - the shipment weight must fit the mode's weight range
   - urgent shipments only use modes within the fast-transit distance limit
4. **Best Mode:** the cheapest mode that passes both rules. If none passes, the
   shipment is flagged "No feasible mode".
5. **Dashboard:** KPI cards, shipments by mode, cost by mode, mode share, and
   savings against an all-road baseline.

Cost formula: `Base + (Weight × Rate per kg) + (Distance × Rate per km)`

## Results (on sample data)
- 40 shipments analysed
- Total cost ₹1,72,846 against ₹3,11,536 if everything went by road
- Estimated saving of about 44.5%
- 10 urgent, heavy, long-distance shipments had no compliant mode, which points to
  a gap in the carrier options

## Tools
Microsoft Excel (IF, AND, MIN, CHOOSE, MATCH, COUNTIF, SUMIF, charts)

## Files
- `Freight_Calculator_Project.xlsx`: the full workbook
- `screenshots/`: dashboard images
- `queries.sql`: SQL equivalents of the analysis (optional)

## Limitations
Sample data and assumed rates only. To use it for real, replace the Rate Card and
Shipment Data inputs (blue cells) with actual figures.
