# Customer Churn Analysis — Telco Dataset

**Tools used:** Python, pandas, matplotlib, scikit-learn
**Dataset:** Telco Customer Churn (7,043 customers)

---

## 1. Overview

This project analyzes customer churn patterns for a telecom company, identifies the key factors driving churn, and builds a predictive model to flag at-risk customers for retention outreach.

**Business question:** Which customers are most likely to churn, and what can be done to retain them?

---

## 2. Data Cleaning

- Removed rows with missing/blank `TotalCharges` values
- Converted `TotalCharges` from text to numeric type
- No duplicate records found

Final dataset: **7,032 customers**, 21 features (demographics, account info, services subscribed, billing).

---

## 3. Exploratory Data Analysis

### 3.1 Overall Churn Rate
*(insert your exact % from `churn_overall.png`)*

Roughly 1 in 4 customers in this dataset has churned — a substantial share of the customer base, making retention a high-priority business problem.

![Overall Churn](churn_overall.png)

### 3.2 Churn by Contract Type
*(insert your exact %s from `churn_by_contract.png`)*

Month-to-month customers churn at a dramatically higher rate than those on one- or two-year contracts. **This is the single strongest churn driver identified in this analysis.**

![Churn by Contract](churn_by_contract.png)

### 3.3 Churn by Tenure
*(insert your exact %s from `churn_by_tenure.png`)*

Churn risk is heavily front-loaded: customers in their first year are far more likely to leave than long-tenured customers. Retention efforts are most valuable when targeted early in the customer lifecycle.

![Churn by Tenure](churn_by_tenure.png)

### 3.4 Churn by Internet Service Type
*(insert your exact %s from `churn_by_internet.png`)*

Fiber optic customers show a higher churn rate than DSL or no-internet customers — commonly linked to price sensitivity for this service tier.

![Churn by Internet Service](churn_by_internet.png)

### 3.5 Churn by Tech Support
*(insert your exact %s from `churn_by_techsupport.png`)*

Customers without Tech Support churn noticeably more than those with it — suggesting that service-quality perception, not just price, plays a role in churn decisions.

![Churn by Tech Support](churn_by_techsupport.png)

### 3.6 Monthly Charges: Churned vs Retained
Churned customers tend to have higher monthly charges on average, reinforcing the price-sensitivity signal seen in the contract and internet-service findings.

![Monthly Charges Distribution](churn_by_monthly_charges.png)

---

## 4. Predictive Model: Logistic Regression

Three model configurations were tested to evaluate the trade-off between overall accuracy and the ability to actually catch churners — the metric that matters most for a retention use case.

| Model | Accuracy | Churn Recall | Churn Precision | Missed Churners | False Alarms |
|---|---|---|---|---|---|
| 1. Default (threshold 0.5) | 80% | 53% | 64% | 175 | 110 |
| 2. Balanced Class Weight | 76% | 63% | 55% | ~138 | ~181 |
| 3. Adjusted Threshold (0.35) | 77% | 71% | 54% | 107 | 223 |

**Why this comparison matters:** the default model looks best on accuracy alone, but it misses nearly half of all actual churners — a poor outcome for a retention use case. Adjusting the model's decision threshold trades some precision for a large recall gain, catching 71% of churners instead of 53%.

**Recommended model: Threshold-Adjusted (0.35).** The cost of a missed churner (lost recurring revenue) outweighs the cost of a false positive (an unnecessary retention email), making this the financially sound choice when retention outreach is low-cost.

![Model Comparison](model_comparison.png)

### Top Predictors of Churn
*(insert your top 5-6 features from the coefficients table)*

---

## 5. Recommendations

1. **Target month-to-month customers** — the highest-churn segment by a wide margin. Consider incentivizing longer-term contracts with a discount or loyalty perk.
2. **Focus retention efforts in the first 12 months** — churn risk drops sharply after year one.
3. **Bundle Tech Support / Online Security** — customers without these services churn more; offering a free trial period could reduce early cancellations.
4. **Use the predictive model as a screening layer** — combine model-flagged customers with the business-rule segments above (month-to-month, low tenure, no tech support) to prioritize outreach, rather than relying on either signal alone.

---

## 6. Files in This Project

```
02-churn-analysis/
  telco_customer_churn.csv
  clean_and_eda.py
  churn_model.py
  churn_overall.png
  churn_by_contract.png
  churn_by_tenure.png
  churn_by_internet.png
  churn_by_techsupport.png
  churn_by_monthly_charges.png
  model_comparison.png
  churn_analysis_report.md
```
