# Customer Churn Analysis — Fit.ly Datacamp Project

**Why do subscribers leave a fitness app, and what can the business do about it?**

An end-to-end churn analysis for Fit.ly, a subscription fitness app. I cleaned and joined three inconsistent data sources, found what drives churn, set a KPI for leadership to track, and turned the results into a written report and a 10-minute presentation for senior leadership.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20wrangling-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-visualisation-11557c)
![SciPy](https://img.shields.io/badge/SciPy-statistical%20tests-8CAAE6?logo=scipy&logoColor=white)

> **Context:** case study built from a Data Analyst practical exam brief. The data is synthetic and was provided with the brief.

---

## Key findings

| | Finding | Evidence |
|---|---|---|
| 1 | **Slow support is the strongest churn signal** | Customers with any ticket open more than 12 hours churned at **88%**, against **3%** for everyone else |
| 2 | **Customers who never use the app leave** | 38% of customers logged no activity in six months; **52%** of them churned |
| 3 | **Tracking workouts builds loyalty** | Only **1 of 89** customers who tracked a workout churned |
| 4 | **Plan type matters less than behaviour** | Free churns most (38%) and Pro least (19%), but on every plan engaged customers churn at 9% or less |
| 5 | **Two early-warning signals cover almost all churn** | **97%** of churned customers had a slow ticket, no app activity, or both |

<p align="center">
  <img src="charts/06_churn_resolution.png" width="48%" alt="Churn rate by average support resolution time">
  <img src="charts/08_heatmap.png" width="44%" alt="Churn rate by engagement and support speed">
</p>

---

## Business problem

Churn had been creeping up for two quarters while the cost of acquiring new customers was rising. Leadership asked for:

- a clear picture of **what drives churn**, covering engagement, support activity and plan type
- **KPIs** to monitor
- **practical actions** for the next quarter

## Data

| Source | Rows | Fields |
|---|---|---|
| Account info | 400 | customer ID, email, state, plan, list price, churn status |
| Customer support | 918 | ticket time, user ID, channel, topic, resolution time, state, comments |
| User activity | 445 | event time, user ID, event type |

Period covered: 5 June – 1 December 2025.

## Approach

### 1. Data validation and cleaning
Every column was checked against the data dictionary and the stakeholder notes. Key issues and how I handled them:

- **Mismatched keys:** accounts used `C10000` and the other files used `10000`. I standardised them and confirmed every match using the ID inside each email address.
- **GDPR erasure requests:** an undocumented `comments` field held 46 data-deletion requests from 43 customers. I removed those customers from **all** sources before analysis.
- **Blank churn flags:** churn was only recorded as `Y`. Following the product team's definition, I treated blanks as "not churned".
- **Mislabelled field:** the support `state` column held only 0/1 values, not US states. I excluded it and flagged it for Engineering.
- **Placeholder values:** 39 tickets had channel `-`. I recoded these as "unknown" and kept them.
- **Zero activity is a signal:** customers with no events or no tickets were kept with a count of zero rather than dropped.

Every decision is logged in the [written report](reports/Fitly_Churn_Written_Report.pdf).

### 2. Feature engineering
The cleaned files were combined into **one row per customer**: event counts by type, ticket counts by topic, and average and longest resolution time.

### 3. Exploratory analysis
I compared churned and retained customers across engagement, support and plan, using a chi-squared test (plan) and a Mann-Whitney U test (resolution time, p < 0.001).

### 4. KPI definition

**12-hour resolution rate** = tickets closed within 12 hours ÷ all tickets

| Metric | Current value | Proposed target |
|---|---|---|
| 12-hour resolution rate | **74.1%** (579 of 781 tickets) | 90% |
| At-risk customer rate (slow ticket or no app use) | **28.8%** (75 of 260 active customers) | Downward trend |

I chose this metric because it is a *leading* indicator: it can be acted on before a customer cancels, unlike churn itself.

<p align="center">
  <img src="charts/09_metric_trend.png" width="60%" alt="Monthly 12-hour resolution rate">
</p>

## Recommendations

1. **Set a 12-hour support standard:** a 90% target, automatic escalation for any ticket open 8 hours, and staffing reviewed against ticket volume.
2. **Contact at-risk customers every week:** Customer Success works through a list of customers with a slow ticket or no app use.
3. **Build onboarding around tracking a first workout,** the habit most strongly linked to retention.
4. **Re-engage Free users before upselling** them.
5. **Pilot before scaling,** because churn dates are not recorded and causation still needs to be confirmed.

## Deliverables

| File | Description |
|---|---|
| [`reports/Fitly_Churn_Written_Report.pdf`](reports/Fitly_Churn_Written_Report.pdf) | Full report: validation, analysis, metric and recommendations |
| [`reports/Fitly_Churn_Leadership_Slides.pdf`](reports/Fitly_Churn_Leadership_Slides.pdf) | 10-slide deck for senior leadership |
| [`reports/Speaker_Notes.txt`](reports/Speaker_Notes.txt) | Talk track for a 10-minute presentation |
| [`notebooks/fitly_churn_analysis.ipynb`](notebooks/fitly_churn_analysis.ipynb) | Reproducible analysis notebook |
| [`charts/`](charts/) | All 9 figures |
| [`data/customer_level_merged_clean.csv`](data/customer_level_merged_clean.csv) | Cleaned customer-level dataset (personal data removed) |

## Repository structure

```
fitly-churn-analysis/
├── charts/          # PNG figures used in the report and slides
├── data/
│   ├── raw/         # place the original CSVs here
│   └── customer_level_merged_clean.csv
├── notebooks/       # analysis notebook
├── reports/         # written report, slides, speaker notes
├── requirements.txt
└── README.md
```

## How to reproduce

```bash
git clone https://github.com/lazziemapfurira/fitly-churn-analysis.git
cd fitly-churn-analysis
pip install -r requirements.txt
# add the three original CSVs to data/raw/
jupyter notebook notebooks/fitly_churn_analysis.ipynb
```

## Limitations

- No signup or cancellation dates, so churn cannot be trended over time and the direction of cause cannot be confirmed.
- Activity gaps may reflect system outages, which are not backfilled.
- The billing period for list price is undocumented.

## Skills demonstrated

Data validation and cleaning · joining data from multiple sources · GDPR-aware data handling · exploratory data analysis · hypothesis testing · KPI design · data visualisation · communicating with stakeholders

---

**Lazarus Mapfurira** · Data Analyst · Harare, Zimbabwe · [GitHub](https://github.com/lazziemapfurira)
