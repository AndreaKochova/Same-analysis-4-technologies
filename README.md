# Bike Sharing Analytics — One Dataset, Four Technologies

**Status:** Completed

**Tech Stack:** Python (pandas, Matplotlib) | R (dplyr, ggplot2) | Excel VBA | Power BI (Power Query, DAX)

## Overview

This project demonstrates how the same data analytics problem can be solved independently using four different technologies.

Using the UCI Bike Sharing Dataset, the project analyzes rental demand across hours, working-day categories, weather conditions, and months. The main objective was to reproduce equivalent analytical results across different tools and verify their numerical consistency.

## Project Objectives

- Perform data inspection, validation, and transformation using different technologies.
- Calculate consistent KPIs and grouped statistics from the same source dataset.
- Compare data manipulation and visualization approaches across Python, R, Excel, and Power BI.
- Automate analytical reporting using Excel VBA.
- Develop an interactive Power BI dashboard with DAX measures and filtering.
- Validate the numerical consistency of the analytical results across all implementations.

## Methodology

Each technology independently processes the original dataset and produces the same five standardized output tables:

| Output | Description |
|---|---|
| summary.csv | Total rentals and average hourly demand |
| hourly.csv | Average rentals by hour |
| workingday.csv | Average rentals by working-day category |
| weather.csv | Average rentals by weather category |
| monthly.csv | Monthly rental totals |

The results will be compared programmatically to identify discrepancies and verify analytical consistency.

## Cross-Technology Validation

All **20 output files** were compared, with Python serving as the reference implementation.

All **15 cross-tool comparisons passed**, with a maximum numerical difference of approximately **4.83 × 10⁻¹³**, attributable to floating-point precision.

This confirms numerical consistency across the implementations for the defined analytical metrics.

## Key Findings

- **Peak demand:** 17:00 had the highest average rental demand, approximately 461 rentals per recorded hour.
- **Working days:** Average hourly rentals were approximately 6.5% higher on working days than on weekends or holidays.
- **Weather:** Less favorable weather categories were associated with lower average rental activity.
- **Annual growth:** Total recorded rentals increased by approximately 64.9% from 2011 to 2012.

These findings describe observed associations rather than causal effects. See also `report\report.md`
## Project Files

- `python/` - pandas analysis and Matplotlib visualizations
- `r/` - dplyr analysis and ggplot2 visualizations
- `excel_vba/` - spreadsheet automation source
- `powerBI/` - interactive Power BI report with DAX measures
- `results/` - CSV outputs and generated charts
- `report\report.md` - concise analytical report with methodology, results, and interpretation


## Dataset

**Source:** UCI Machine Learning Repository — Bike Sharing Dataset

**Reference**: [1] Fanaee-T, H. (2013). Bike Sharing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5W894.

**Link:** https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset

The dataset contains 17,379 recorded hourly observations from 2011–2012, including timestamps, rental counts, weather information, and working-day indicators.

## Key Principle

**One dataset. One analytical objective. Four independent implementations. Consistent, verifiable results.**