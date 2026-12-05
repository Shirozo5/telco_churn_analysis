# Telco Customer Churn Analysis & Prediction

Finding out why telecom customers leave, and building a model that flags customers at risk of churning so retention offers can be targeted.

**Tools:** Python, pandas, matplotlib, scikit-learn, Jupyter

---

## The Problem

Losing customers costs more than keeping them. This project answers two questions:

1. **Why do customers churn?** (exploratory analysis in `analysis.ipynb`)
2. **Which customers are likely to churn next?** (predictive model in `Regression_Model.ipynb`)

## Dataset

[Telco Customer Churn (Kaggle, blastchar)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn): 7,043 customers with demographics, account details, subscribed services and a churn label.

**Cleaning:** `TotalCharges` is stored as text and contains blank values. It was converted to numeric and the 11 unusable rows were removed, leaving **7,032 customers**.

## Exploratory Analysis

### Overall churn
**26.6%** of customers churned, roughly 1 in 4.

![Overall Churn](churn_overall.png)

### Churn by contract type
Month-to-month customers churn at **42.7%**, versus **11.3%** on one-year contracts and **2.8%** on two-year contracts. Contract type is the strongest single driver in this analysis.

![Churn by Contract](churn_by_contract.png)

### Churn by tenure
Churn risk is concentrated early in the customer lifecycle: **47.7%** churn in the first year, falling to **28.7%** (1-2 years), **20.4%** (2-4 years) and **9.5%** (4+ years).

![Churn by Tenure](churn_by_tenure.png)

### Churn by internet service
Fiber optic customers churn at **41.9%**, more than twice the rate of DSL customers (**19.0%**). Customers without internet service churn least (**7.4%**).

![Churn by Internet Service](churn_by_internet.png)

### Churn by payment method
Customers paying by electronic check churn at **45.3%**, versus **15-19%** for every other method (mailed check 19.2%, bank transfer 16.7%, credit card 15.3%).

![Churn by Payment Method](churn_by_payment.png)

### Churn by tech support
Among customers with internet service, those **without** tech support churn at **41.6%**, versus **15.2%** for those with it. Online security shows the same pattern (41.8% vs 14.6%). Online backup (39.9% vs 21.6%) and device protection (39.1% vs 22.5%) show a smaller gap.

![Churn by Tech Support](churn_by_techsupport.png)

### Monthly charges
Churned customers pay more on average: **$74.44** a month versus **$61.31** for retained customers.

![Monthly Charges Distribution](churn_by_monthly_charges.png)

Tenure has the strongest correlation with churn among the numeric fields (-0.35: longer-tenured customers churn less), followed by monthly charges (+0.19).

## Predictive Model

Logistic regression, trained on 80% of the data and tested on the remaining 20% (stratified, so the churn share is the same in both). Categorical fields are one-hot encoded and numeric fields are standardized.

Three configurations were compared, because for retention the key metric is **recall on churners** (how many real churners the model catches), not just overall accuracy:

1. **Default:** standard settings, predicts churn when probability is 0.5 or higher
2. **Balanced class weight:** penalizes missing a churner more heavily during training
3. **Adjusted threshold:** the default model, but flags a customer as churn from 0.35 probability

<!-- MODEL_RESULTS_START -->
Run `Regression_Model.ipynb` to fill in this table.
<!-- MODEL_RESULTS_END -->

![Model Comparison](model_comparison.png)

Raising recall always costs extra false alarms. The right balance depends on how cheap a retention offer is compared with losing a customer.

### What drives churn in the model

Coefficients of the default model. Numeric fields are standardized, and each categorical coefficient is relative to that field's baseline category.

<!-- PREDICTORS_START -->
Run `Regression_Model.ipynb` to fill in this table.
<!-- PREDICTORS_END -->

![Top Churn Predictors](churn_feature_importance.png)

## Recommendations

1. **Target month-to-month customers, especially in their first year.** This is where churn is highest by a wide margin. Offer an incentive to move to a one- or two-year contract.
2. **Move electronic-check customers to automatic payment.** Their churn rate is about 3x that of other payment methods. A small discount for switching could help.
3. **Bundle Tech Support and Online Security** for internet customers. A free trial period is a low-cost test.
4. **Review fiber optic pricing and service quality.** Fiber customers churn at more than twice the DSL rate.
5. **Use the model as a screening layer.** Combine its churn flags with the segments above to prioritize outreach.

## Limitations

- These are associations in historical data, not proof of cause. For example, tech support may be a signal of customer engagement rather than the reason customers stay.
- The model is a simple baseline. Tree-based models and feature engineering could improve results.
- The decision threshold should be tuned to the real cost of a retention offer.

## Project Structure

```
telco_churn_analysis/
├── README.md
├── Telco-Customer-Churn.csv
├── analysis.ipynb                   # cleaning, EDA and charts
├── Regression_Model.ipynb           # models, comparison and README tables
├── churn_overall.png
├── churn_by_contract.png
├── churn_by_tenure.png
├── churn_by_internet.png
├── churn_by_payment.png
├── churn_by_techsupport.png
├── churn_by_monthly_charges.png
├── model_comparison.png
├── Churn_EDA_Report.pdf             # EDA Report
└── churn_feature_importance.png
```

## How to Run

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook
```

1. Run all cells in `analysis.ipynb`. It creates the 7 exploratory charts.
2. Run all cells in `Regression_Model.ipynb`. It creates the 2 model charts and fills the two model tables in this README.

## Skills Demonstrated

Data cleaning, exploratory data analysis, data visualization, classification modeling, one-hot encoding and scaling, handling class imbalance, threshold tuning, translating model results into business recommendations.

