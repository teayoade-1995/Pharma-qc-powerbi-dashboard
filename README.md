# Pharma QC Dashboard - Power BI Project

## Overview
Built an interactive Power BI dashboard to monitor Quality Control performance for 400 pharmaceutical batches (Jan - Nov 2026).

This dashboard turns raw QC data into a live view that a Quality Manager can use every morning to see what is failing and where.

## Dataset
- Source: qc_batches (400 batches)
- Period: Jan - Nov 2026
- Fields: batch_id, product, machine, analyst, test_type, result, fail_reason, test_date, batch yield, test time

## Tools Used
- Power BI Desktop
- DAX (Measures for Fail Rate, Pass Rate, Average Yield, Average Test Time)
- Power Query

## Dashboard Visuals

**KPI Cards (Top Row)**
- Total Batches: 400
- Total Fails: 26
- Fail Rate: 6.50%
- Pass Rate: 93.50%
- Average Batch Yield: 93.61
- Average Test Time (hours): 4.87

**Charts**
- Fail Rate by Machine - Horizontal Bar Chart
- Fails by Deviation Type - Horizontal Bar Chart
- Fail Rate by Month - Line Chart (Jan - Nov)
- Average Batch Yield by Product (%) - Column Chart

**Slicers / Filters**
- Product, Month, Machine, Analyst, Test Result

**Key Finding Box**
- Highlights HPLC-02 problem, Impurity high cause, and calibration recommendation directly on the dashboard

## Key Findings
1. Overall fail rate: 6.50% (26 fails out of 400 batches)
2. HPLC-02 is the worst machine: 10.71% fail rate -  1.65x the site average
3. Top fail reason: Impurity high - 11 of 26 fails (42%)
4. Strongest signal in the data: HPLC-02 + Impurity high = 9 fails - 1/3 of ALL failures

## Business Impact
A Quality Manager can filter by HPLC-02 and immediately see the Impurity problem, instead of digging through Excel.
Fixing HPLC-02 could reduce total failures by ~35%.

## Files in this Repo
- Pharma_QC_Dashboard.pbix - Power BI file (open in Power BI Desktop)
- Pharma_QC_Dashboard.pdf - Dashboard export (view instantly)

## Author
Aspiring Data Analyst | Pharma QC & Manufacturing Analytics
