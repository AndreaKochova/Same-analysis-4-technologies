# Bike Sharing Demand Analysis Across Four Technologies

## Summary
This self-study project aims to examine bike-sharing demand of the provided dataset. The same analytical objectives were set to be completed with four separate technologies, namely Python, R, VBA (spreadsheet-based analysis), and PowerBI (+ DAX). The independent implementations produced consistent results, showing clear hourly patterns, differences associated with weather, and growth in recorded rentals between 2011 and 2012.

## Introduction
The UCI Bike Sharing Dataset (Fanaee-T, H. (2013)) contains 17379 recorded hourly observations from the time frame 2011-2012, including rental counts, dates, working-day indicators, and weather categories. Thus, it presents itself as a small, structured dataset for performing and comparing data-analysis workflows across various technologies.

## Aims
- Analyse rental demand by hour, working-day status, weather, and month.
- Reproduce the same calculations using Python (pandas), R (dplyr), spreadsheet formulas/macros (VBA), and Power BI (DAX).
- Check whether independently generated results agree numerically.

## Methods
Each implementation used the original `hour.csv` dataset. The analysis calculated total rentals, mean rentals per recorded hour, mean demand by hour, working-day status and weather category, and monthly rental totals. Subsequently, each tool exported five comparable CSV tables: `summary`, `hourly`, `workingday`, `weather`, and `monthly`.

Outputs were compared by grouping key and numerical value, allowing for small floating-point differences. This is **cross-tool result validation**.

## Results
All **20 exported CSV files** were present, and all **15 comparisons** against the Python reference passed. The largest observed numerical difference was approximately **4.83 × 10⁻¹³**.

| Indicator | Result |
|---|---:|
| Total rentals (2011–2012) | 3,292,679 |
| Mean rentals per recorded hour | 189.46 |
| Highest-demand hour | 17:00 — 461.45 rentals/hour |
| Working-day mean | 193.21 rentals/hour |
| Non-working-day mean | 181.41 rentals/hour |
| Clear/partly cloudy weather mean | 204.87 rentals/hour |
| Light rain/snow weather mean | 111.58 rentals/hour |
| Total rentals in 2011 | 1,243,103 |
| Total rentals in 2012 | 2,049,576 |

## Interpretation
Firstly, average demand peaked in the evening time. The mean rental demand reaches its maximum at **17:00 (461.45 rentals per observed hour)**. There is also a morning peak at **08:00 (359.01)**, consistent with commuting-related usage. The 17:00 mean is about **28.5% higher** than the 08:00 mean.

Then, looking at the type of day, it can be seen that there is a higher overall mean on working days. The mean hourly rentals are **193.21** on working days compared with **181.41** on weekends/holidays, which comes to a difference of **11.80 rentals (6.5%)**. It is important to note that these are averages across recorded hours, not necessarily comparable totals per calendar day.

The weather category also proved to affect the demand. The average hourly rentals are **204.87** in weather category 1, **175.17** in category 2, **111.58** in category 3, and **74.33** in category 4. Poorer conditions are associated with lower observed use. This descriptive comparison, however, does not establish a causal weather effect. Importantly, sample sizes by weather category were not checked in this aggregate-output validation.

Over the years a substential increase in demand. The dataset records **1,243,103 rentals in 2011** and **2,049,576 in 2012**, an increase of **806,473 (64.9%)**. Critically, this is a descriptive historical comparison and does not establish the reason for the increase.

Lastly, there was a seasonal and monthly variation. The highest monthly total in these exports is **218,573 in September 2012**, whereas **January 2011 has 38,189**. Monthly rentals tend to be higher during warmer parts of the year, though differences across years and months may reflect several factors.

The agreement across tools supports the reproducibility of the defined aggregate calculations. The findings are descriptive: differences between categories do not by themselves establish causal effects, and averages reflect recorded hours rather than imputed missing periods.

## Conclusion
The present project showcases the possibility for one to acquire their desired results/outputs, independent of the tool availbale. The findings further confirm this, as they showed negligable variations between their outputs. It can be concluded that with the right steps in the respective tool envirnoment one can achieve their analytical goals, and even reproduce them with a completely different tool. 

## References
1. Fanaee-T, H. (2013). *Bike Sharing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5W894
