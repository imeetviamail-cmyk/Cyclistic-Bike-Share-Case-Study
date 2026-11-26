# Cyclistic Bike-Share Case Study

**Business Question:** How do annual members and casual riders use Cyclistic bikes differently?

**Study Period:** 1 November 2025 – 31 October 2026

## 1. Project Overview

This project analyses differences in bike usage between Cyclistic annual members and casual riders using 12 months of historical Divvy trip data. The objective is to identify distinct riding patterns that could inform marketing strategies aimed at encouraging casual riders to consider annual membership.

The final study population comprised **6,294,288 rides**.

## 2. Data and Tools

**Data Source:** [Divvy Historical Trip Data Archive](https://divvy-tripdata.s3.amazonaws.com/index.html)

**Data Provider:** Motivate International Inc.

The analysis used 12 monthly CSV datasets covering November 2025 through October 2026.

**Tools used:**

- **Microsoft Excel** — monthly data preparation and calculated fields.
- **Python and Pandas** — data consolidation, cleaning and analysis.
- **Jupyter Notebook** — analytical workflow and documentation.
- **Kaggle** — hosting and running the refined notebook.

## 3. Data Preparation and Analysis

The monthly datasets were consolidated and checked for duplicate ride IDs, study-period boundaries, abnormal ride durations, missing station information and rider-category consistency.

**Key processing results:**

- 35 cross-file duplicate ride IDs were removed.
- 128 rides outside the study period were excluded from the final study population.
- 5,157 rides with flagged durations were retained in the dataset but excluded from duration comparisons.
- 20.68% of study rides had missing start-station information.

The analysis compared ride volume, duration, weekday, hourly, monthly/seasonal and bicycle-type patterns between the two rider categories.

## 4. Key Findings

- **Ride volume:** Annual members accounted for 64.42% of rides, compared with 35.58% for casual riders.
- **Ride duration:** Casual rides averaged 17.44 minutes, while member rides averaged 11.87 minutes.
- **Weekday pattern:** Weekends accounted for 37.75% of casual rides and 23.72% of member rides.
- **Hourly pattern:** Both groups peaked at 5 p.m.; members showed a stronger early-morning pattern.
- **Seasonal pattern:** May–September accounted for 69.33% of casual rides and 58.49% of member rides.
- **Bicycle type:** Electric bikes accounted for 76.06% of casual rides and 69.84% of member rides.

## 5. Business Recommendations

Based on the observed riding patterns, three approaches are proposed for testing:

1. **Weekend promotions:** Test targeted membership messages and trial offers during weekends.
2. **Warm-season promotions:** Communicate the costs and benefits of casual passes compared with annual membership during the peak casual-riding season.
3. **Riding-based messaging:** Test membership messages addressing longer rides and electric-bike use, subject to actual membership pricing and product terms.

These are proposed strategies, not proven conversion methods. Their effectiveness would need to be assessed through marketing tests.

## 6. Limitations

The dataset records rides, not unique customers. It does not establish individual motivations, trip purposes or the causes of observed riding patterns. Missing station information restricts station-level analysis, and the findings do not demonstrate marketing campaign effectiveness.

## 7. Data Attribution

Data was obtained from the [Divvy Historical Trip Data Archive](https://divvy-tripdata.s3.amazonaws.com/index.html). Its use and attribution are subject to the applicable [Divvy Data License Agreement](https://divvybikes.com/data-license-agreement).

No attempt was made to identify individual riders or link trip records to personal or payment information.

## 8. Project Files

- **Final Study Report:** [Portfolio Copy (Word)](Portfolio_Copy.docx)
- **Jupyter Notebook:** [Cyclistic Bike-Share Analysis — Kaggle](https://www.kaggle.com/code/willy74/cyclistic-bike-share-analysis-google-ada)
