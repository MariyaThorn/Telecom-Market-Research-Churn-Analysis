# Customer Churn and Retention Analysis

**Which customers are likely to leave, why, and what should we do about it?**

An end-to-end analysis that validates the data, tests why customers churn, ranks customers by churn risk, and designs a retention pilot. Telecom data is used as a stand-in to demonstrate a method that applies to digital banking.

## At a glance

| | |
|---|---|
| **Data** | 100,000 telecom customers (a balanced sample, about 49.6% churn) |
| **Tools** | Python (pandas, scipy, scikit-learn, XGBoost), Power BI |
| **Approach** | PDCA: Plan, Do, Check, Act |
| **Status** | Analysis and model complete. **Pilot designed, not yet run** |

## Key results

> Fill these in from your final run.

- **Churn drivers:** [for example, churners have older equipment (X vs Y days) and lower usage, but each effect is small]
- **Hypotheses:** H1 [verdict], H2 [verdict], H3 [verdict] (see the table in the notebook)
- **Model:** the top 10% of customers by risk contains churners [X] times as often as a random 10% (lift), with ROC-AUC [X]
- **Pilot:** top 20% by risk, split 50/50 into offer and control, [X] customers per group needed

## 1. Business problem

Customers leave before we act. The goal is to find out who is at risk, understand why, and plan a retention offer whose effect can be measured.

**Marketing hypothesis:** a targeted retention offer to high-risk customers will reduce their churn.

| ID | Business hypothesis |
|---|---|
| H1 | Customers whose minutes fell churn more |
| H2 | Customers with devices over 1 year old churn more |
| H3 | Customers with no care calls churn more |

**Goal and indicators**

| Type | Measure | Target |
|---|---|---|
| KGI | Churn of high-risk customers, offer vs control | 20% relative reduction |
| KPI | Model top-10% lift | at least 1.5 |
| KPI | Model ROC-AUC | at least 0.68 |
| KPI | Offer group contacted | at least 90% |
| KPI | Net benefit of campaign | above 0 |

## 2. Data

## Source
The dataset comes from **Company A**, an anonymous telecommunications service provider. It contains historical customer information across two linked tables.

| File | Rows | Columns | Content |
|---|---|---|---|
| `Client.csv` | 100,000 | 50 | Customer information |
| `Record.csv` | 100,000 | 51 | Customer information, including the churn target |

The tables are joined one to one on `Customer_ID`, giving 100,000 customers and about 100 columns.

## Target
`churn` (1 = left, 0 = stayed). About 49.6% of customers churned, so the sample is **balanced** and does not represent the real churn rate.

## Notes for use
- The company is anonymous, so the data cannot be linked to a real organisation or its real churn rate.
- Telecom data is used as a stand-in for digital banking. Findings describe these telecom customers.
- Some columns contain missing values and impossible negative values. The notebook documents how each is handled.
- The notebook excludes ethnicity, marital status, children and foreign travel from the model.

## 3. Method (PDCA)

| Stage | Content |
|---|---|
| **Plan** | Business problem, three hypotheses, KGI and KPIs, decision rules |
| **Do** | Validation, EDA, distribution checks, hypothesis tests, data preparation, XGBoost model, out-of-fold scoring, pilot assignment |
| **Check** | Model KPIs (lift, ROC-AUC), pilot sample size, KPI status table |
| **Act** | Pilot plan and next steps |

### Data validation

Checks: duplicate IDs, records lost in the merge, invalid target values, duplicate rows ignoring the ID, negative values (revenue, monthly charge, equipment age), columns over 30% missing, and columns that nearly copy the target.

- Negative values were set to 0.
- Columns with many missing values are kept, with an imputer plus a "was missing" flag. `numbcars` is dropped.

### Statistical choices

- Numeric comparisons use **Mann-Whitney U**, because the variables are strongly skewed. Effect size is reported beside the p-value.
- The three hypotheses compare churn rates with a **two-proportion z-test**, 95% confidence intervals and Holm correction.
- A hypothesis is "Supported" only if it is significant **and** the gap is at least 3 percentage points.

### Model

- XGBoost with a median imputer and missing flags, 70/30 stratified split.
- Ethnicity, marital status, children and foreign travel are excluded.
- Pilot risk scores are **out-of-fold** (5-fold), so no customer is scored by a model that trained on them.
- Scores rank customers. They are not real-world probabilities.

## 4. Pilot design

| Item | Plan |
|---|---|
| Population | Top 20% by risk score |
| Split | Random 50/50 into offer and control |
| Sample size | `sample_size(0.04, 0.032)` gives 8,511 per group (80% power, 5% significance) |
| Analysis | Everyone analysed as assigned, difference reported with its 95% interval |

The 4% and 3.2% churn figures are **assumptions**, to be replaced with real baseline churn.

## 5. Dashboard

Power BI, four pages following the PDCA cycle:

| Page | Shows |
|---|---|
| Plan | KPI table with status, hypotheses |
| Do | Churn by usage and device age, risk score distribution, hypothesis verdicts |
| Check | Model KPIs: Met, Not met or Pending |
| Act | Pilot plan and next steps |

Pending pilot results are shown as **Pending**, not filled with placeholder numbers.

## 6. Limitations

- Telecom data, not banking data.
- Balanced sample, so churn rates and risk scores are not real-world probabilities.
- The 4% to 3.2% churn figures, margin, months kept and contact cost are assumptions.
- **No campaign has been run**, so there is no evidence yet that an offer reduces churn.
- The model's KPI targets were proposed after the first results were seen.
- No validation on a later period.
- Remaining demographic proxies (income, neighbourhood segment) need a fairness review.
- Hypotheses were suggested by exploring this data and need confirming on a new period.

## 7. Next steps

1. Run the pilot and collect `Customer_ID`, `contacted`, `churned` for both groups.
2. Compare offer and control, and update the three pending KPI rows.
3. Repeat the analysis on banking data, with true RFM built from transaction dates.
4. Confirm the hypotheses on a new period.

## 8. How to run

1. Open `notebook/Customer-Churn-Analysis.ipynb` in Google Colab.
2. Set `DATA_DIR` to the folder containing `Client.csv` and `Record.csv`.
3. Choose **Run all**. Output files are saved to the same folder.

## Acknowledgement 
*This dataset provided by GCI World Matsuo-Iwasawa Laboratory*
