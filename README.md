# Instagram Creator Engagement and Brand Deal Analysis

## Overview

This is a learning portfolio project by Arijit Majumder, MBA Data Analytics graduate and fresher Data Analyst.
Industry: Social media. Primary tool: Power BI. Dashboard font: Didot style display serif.

Business question: Which niches earn brand deals without needing the largest follower counts?

## Data honesty note

The dataset is clearly labelled realistic synthetic data generated for learning.
It is not internal company data and it does not claim any real company performance.
Every insight below was computed from the included cleaned CSV with 3,840 records.

## Dashboard

![Dashboard](dashboard.png)

The dashboard uses a company inspired colour theme, KPI cards, a category bar chart,
a monthly trend, an outcome rate chart and a scatter view. It is not a plain white template.

## Key insights

| Metric | Value | Business meaning |
|---|---|---|
| Records analysed | 3,840 | Enough rows to compare categories and months with stable averages |
| Total engagements per post | 181.38 crore engagements | Overall scale of the analysed activity |
| Average engagements per post | 4.72 lakh engagements | Typical value before skew is considered |
| Median engagements per post | 4.48 lakh engagements | Midpoint record, useful beside the mean |
| Average posts per month | 22.0 | Operating level of the secondary driver |
| Brand Deal Received rate | 28.3% | Share of records reaching the tracked outcome |
| Top category | Tech | Largest contributor at 20.8% of total value |
| Top segment | 10K to 100K | Largest segment at 25.5% of total value |
| Peak month | January 2025 | Highest monthly total at 17.06 crore engagements |
| Correlation, value with secondary metric | 0.37 | Direction and strength of association, not causation |
| Average rating | 3.96 out of 5 | Experience quality signal in the synthetic records |

## Category summary

| Creator Niche | Records | Total value | Outcome rate |
|---|---|---|---|
| Tech | 574 | 37.71 crore engagements | 36.1% |
| Comedy | 583 | 34.14 crore engagements | 28.3% |
| Travel | 584 | 29.97 crore engagements | 27.1% |
| Fashion | 874 | 28.18 crore engagements | 27.9% |
| Food | 604 | 27.43 crore engagements | 25.3% |
| Fitness | 621 | 23.96 crore engagements | 25.4% |

## Segment summary

| Follower Band | Records | Total value | Outcome rate |
|---|---|---|---|
| 10K to 100K | 963 | 46.22 crore engagements | 28.6% |
| Under 10K | 983 | 46.21 crore engagements | 30.3% |
| Above 1M | 960 | 45.14 crore engagements | 26.7% |
| 100K to 1M | 934 | 43.82 crore engagements | 27.4% |

## Process, step by step

1. Framed the business question before touching the data, so every chart answers a decision.
2. Generated clearly labelled synthetic records with a fixed random seed for reproducibility.
3. Checked missing values, duplicates, date range and numeric ranges after generation.
4. Standardised category and segment labels so grouping does not split the same label twice.
5. Created the cleaned CSV with one row per record and typed columns for engagements_per_post, posts_per_month and brand_deal_received.
6. Aggregated by creator_niche to compare volume, total value, average value and outcome rate together.
7. Aggregated by follower_band to see whether segment mix explains category differences.
8. Built a monthly trend to separate steady movement from one month spikes.
9. Compared mean with median to spot skew from large records.
10. Measured correlation between engagements_per_post and posts_per_month and treated it as association, not proof of cause.
11. Ranked categories and segments so recommendations start where impact is largest.
12. Designed the dashboard with KPI cards first, then category, trend, outcome and scatter views.
13. Used Didot style display serif on the dashboard so this project has its own visual identity.
14. Wrote findings only from numbers computed in the included data file.
15. Added limitations and a short interview explanation so the work can be defended honestly.

## Findings and recommendations

### Finding 1: Tech leads on total value

It contributes 37.71 crore engagements, which is 20.8% of the total across 3,840 records.

Recommendation: Protect the drivers behind this category first, because small percentage gains here move the overall number most.

### Finding 2: Tech has the strongest outcome rate

Its brand deal received rate is 36.1%, against 25.3% for Food.

Recommendation: Study what differs in process, mix and timing before copying the playbook to weaker categories.

### Finding 3: 10K to 100K is the largest segment

It accounts for 25.5% of total value.

Recommendation: Segment level targets should reflect this weight instead of treating every segment as equal.

### Finding 4: Peak month was January 2025

Monthly value reached 17.06 crore engagements in that month.

Recommendation: Check whether seasonality, campaigns or supply explain the peak before forecasting it forward.

### Finding 5: Average value sits above the median

Mean is 4.72 lakh engagements and median is 4.48 lakh engagements, so larger records pull the average up.

Recommendation: Report median beside mean in reviews so a few large records do not hide the typical experience.

### Finding 6: Secondary metric moves with value, correlation 0.37

Average posts per month is 22.0 across the dataset.

Recommendation: Treat this as association only. Test changes on a small cohort before claiming cause and effect.

### Finding 7: Overall outcome rate is 28.3%

Average rating is 3.96 out of 5 in the synthetic records.

Recommendation: Set the next improvement target from the best category rate, then track weekly with the same definition.

## Files

| File | Purpose |
|---|---|
| README.md | Project file described in the run section |
| dashboard.png | Project file described in the run section |
| data/instagram_creator_powerbi_cleaned.csv | Project file described in the run section |
| linkedin_draft.md | Project file described in the run section |
| DAX_measures.dax | Project file described in the run section |

## How to run or recreate

1. Open the cleaned CSV in the data folder and confirm the column names.
2. Recreate the KPI cards from the key insights table definitions.
3. Build the category bar chart, monthly trend, outcome rate chart and scatter view in that order.
4. Apply the colour theme and the Didot style display serif font family used on dashboard.png.
5. For SQL files, load the CSV into a table named records and run queries in order.
6. For Excel files, start on the Summary sheet, then inspect Data and Formulas Used.
7. For the Docker project, run docker compose up from the project folder, then open localhost port 8501.
8. Containers were not claimed as run during creation. The compose file is provided for local verification.

## Skills demonstrated

1. Business question framing for social media analytics.
2. Data cleaning and typed CSV preparation.
3. Aggregation by category, segment and month.
4. KPI definition with mean, median, share and outcome rate.
5. Correlation reading with honest causation limits.
6. Dashboard storytelling with colour, hierarchy and a distinct font.
7. Tool specific work in Power BI.
8. Recommendation writing tied to computed evidence.

## What I learned

1. Averages need medians beside them when large records skew the mean.
2. Category rank changes when volume, value and outcome rate are read together.
3. Monthly peaks need a seasonality check before they become forecasts.
4. A dashboard reads faster when KPI cards answer scale before charts explain mix.
5. Honest synthetic data labelling keeps a learning portfolio credible in interviews.

## Limitations

1. Synthetic data cannot prove real customer or company behaviour.
2. No cost, margin or competitor data is included, so profit conclusions are out of scope.
3. Correlation in this file does not establish cause and effect.
4. Category effects were built into generation, so real data may rank categories differently.
5. The next version should use a public dataset with a cited source and refresh the findings.

## Sixty second interview explanation

I built this social media project to answer one question: Which niches earn brand deals without needing the largest follower counts?
I prepared 3,840 clearly labelled synthetic records, cleaned them into one typed table,
then compared category, segment and monthly views. The headline result is that
Tech contributes 20.8% of total value, while
Tech reaches a 36.1% outcome rate.
I used Power BI for the analysis layer and designed the dashboard in Didot style display serif
so the story is readable in under a minute. My recommendation is to protect the
leading category, learn from the best outcome rate, and test changes on a small
cohort before scaling, because correlation here is not proof of causation.

## Author

Arijit Majumder, fresher Data Analyst. Strongest tools: Power BI, Advanced Excel and SQL.
