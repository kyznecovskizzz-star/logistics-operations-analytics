# Analytical Findings

## 1. Project Overview

This project analyzes unclaimed cargo in logistics operations using Microsoft Excel and Power Query.

The dataset contains 1,500 educational records.

The objective is to identify long-stored cargo, evaluate operational statuses, compare logistics regions and identify areas requiring management attention.

## 2. Data Quality Assessment

The initial data validation identified:

- 10 records with missing cargo status.
- 8 records with missing regional information.
- 6 completely empty rows identified during data preparation.
- 3 records with invalid storage duration values.
- Duplicate records requiring validation.

Missing values were considered during the analysis rather than silently treated as valid categories.

## 3. Storage Duration Analysis

| Storage period | Cargo count |
|---|---:|
| More than 90 days | 1,101 |
| 61–90 days | 212 |
| 31–60 days | 183 |
| 0–30 days | 1 |
| Invalid records | 3 |

The majority of cargo records belong to the over-90-day category.

This indicates a significant concentration of long-stored cargo.

## 4. Operational Status Analysis

| Status | Cargo count | Over 90 days |
|---|---:|---:|
| Verification | 444 | 70.50% |
| Customer notification | 494 | 74.49% |
| Cannot be disposed of | 188 | 77.66% |
| Available for disposal | 364 | 73.08% |
| Missing status | 10 | 80.00% |

Customer notification represents the largest group, with 494 records.

Cannot be disposed of has the highest proportion of cargo stored for more than 90 days among the four named operational statuses.

Records with missing status should be investigated separately.

## 5. Regional Analysis

Share of cargo stored for more than 90 days:

| Region | Share |
|---|---:|
| Central | 76.87% |
| North-West | 77.47% |
| South | 71.43% |
| Ural | 75.13% |
| North Caucasus | 69.92% |
| Siberia | 73.40% |
| Volga | 67.95% |
| Far East | 71.72% |
| Missing region | 75.00% |

The North-West region has the highest share of cargo stored for more than 90 days among the named regions.

The Central and Ural regions also demonstrate relatively high values.

Regional percentages are calculated using records with the corresponding regional classification.

## 6. Business Recommendations

Based on the findings, the following actions may be considered:

1. Prioritize the Customer Notification status due to its large volume.
2. Investigate long-storage cases in the North-West and Central regions.
3. Review operational procedures for cargo that cannot be disposed of.
4. Improve monitoring of storage duration.
5. Introduce regular reporting to track operational performance.
6. Investigate records with missing status or regional information.

## 7. Conclusion

The analysis demonstrates how Excel and Power Query can transform raw operational data into structured analytical information.

The findings help identify areas requiring additional attention and support data-driven operational decisions.

## 8. Project Limitations

This is an educational project based on synthetic data.

The results demonstrate analytical methods and should not be interpreted as actual company performance indicators.
