# Customer Churn and Retention: Project Documentation

**1. Objective**

Find out why customers leave, rank customers by churn risk, and design a retention pilot. Telecom data is used as a stand-in to demonstrate a method that applies to digital banking.

**2. Data**

Client.csv and Record.csv, 100,000 customers each, joined one to one on Customer_ID. Target: churn (about 49.6%). The sample is balanced, so this is not a real churn rate.

**3. Method (PDCA)**

Stage	Content
Plan	Business problem, three hypotheses, KGI and KPIs, decision rules
Do	Validation, EDA, distribution checks, hypothesis tests, data preparation, XGBoost model, out-of-fold scoring, pilot assignment
Check	Model KPIs (lift, ROC-AUC), pilot sample size, KPI status table
Act	Pilot plan and next steps

**4. Data validation**

Checks: duplicate IDs, records lost in merge, invalid target values, duplicate rows ignoring the ID, negative values (revenue, monthly charge, equipment age), columns with over 30% missing values, and columns that nearly copy the target. Negative values were set to 0. Columns with many missing values are kept with an imputer plus a missing flag, except numbcars.

**5. Statistical choices**

Numeric comparisons use Mann-Whitney U, because the variables are strongly skewed. Effect size is reported beside the p-value.
The three business hypotheses compare churn rates with a two-proportion z-test, 95% confidence intervals and Holm correction.
A hypothesis is "Supported" only if it is significant and the gap is at least 3 percentage points.

**6. Model**

XGBoost with a median imputer and missing flags, 70/30 stratified split.
Ethnicity, marital status, children and foreign travel are excluded.
Risk scores for the pilot are out-of-fold (5-fold), so no customer is scored by a model that trained on them.
Scores rank customers. They are not real-world probabilities.

**7. Pilot design**

Population: top 20% by risk score.
Split: random 50/50 into offer and control.
Sample size: sample_size(0.04, 0.032) gives 8,511 per group (80% power, 5% significance). The 4% and 3.2% are assumptions.
After the pilot, analyse everyone as assigned and report the difference with its 95% interval.

**8. Limitations**

Telecom data, not banking data.
Balanced sample, so churn rates and risk scores are not real-world probabilities.
4% to 3.2% churn, margin, months kept and contact cost are assumptions.
No campaign has been run, so there is no evidence yet that an offer reduces churn.
The model targets were proposed after the first results were seen.
No validation on a later period.
Remaining demographic proxies (income, neighbourhood segment) need a fairness review.
Hypotheses were suggested by exploring this data and need confirming on a new period.
