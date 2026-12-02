# Telco Customer Churn | Retention Analysis in Python

**Month-to-month customers accounted for 89% of observed churn.** I analyzed 7,043 telecom customer records to identify where a retention team could focus outreach and what it would need to test before changing offers.

[Explore the analysis notebook](churn.ipynb) · [View the source CSV](Telco-Customer-Churn.csv) · [Browse the project files](https://github.com/Majeedraheem/Telco-Customer-Churn/tree/main)

## What I found

| Customer group | Customers who churned | Churn rate |
| --- | ---: | ---: |
| All customers | 1,869 of 7,043 | 26.5% |
| Month-to-month contract | 1,655 of 3,875 | **42.7%** |
| One-year contract | 166 of 1,473 | 11.3% |
| Two-year contract | 48 of 1,695 | 2.8% |

Churn rate is the share of customers marked `Churn = Yes` within a group. Counts and rates were checked against the source CSV. Electronic check users also had a higher observed churn rate (**45.3%**, 1,071 of 2,365) than customers in any other payment group. Contract type and payment method may overlap with tenure, pricing, and service mix.

![Churn rates by customer and service feature](Churn%20Rates%20by%20Feature.png)

## What action this supports

Prioritize month-to-month customers for a retention pilot. Compare churn within tenure bands first, then test targeted outreach against a control group. Track churn outcomes and the cost of any incentive. The dataset shows associations among observed customer groups. A controlled test would help measure whether outreach changes retention.

## What I built

- Used Python and pandas to inspect customer records and compare churn by contracts, billing, services, tenure, and charges.
- Explored charge-based features and customer segments, and visualized how churn rates varied across groups.
- Prototyped classification pipelines with scikit-learn. The notebook includes logistic regression, tree-based models, and an SVM experiment.

## Supporting charts

### Customer payment methods

![Number of customers by payment method](Payement%20Mothods%20Distrubtion.png)

### Charges by churn status

![Monthly and total charges by churn status](Customers%20Monthy%20%26%20Total%20Charges%20by%20Churn%20Status%20%20.png)

## Additional graphics

- [Feature distributions](All%20Features%20counts.png) and [payment method distribution](Payement%20Mothods%20Distrubtion.png)
- [Monthly and total charges by churn status](Customers%20Monthy%20%26%20Total%20Charges%20by%20Churn%20Status%20%20.png) and [total charges for customers who churned](Total%20Charges%20for%20Customer%20who%20Churned.png)
- Correlations for the [full sample](Correlation.png), [engineered online-service features](Correlation%20fe.png), and [no-service features](Correlation%20fe_NO.png)

## How I verified it

The dataset contains 7,043 unique customer IDs and 11 blank total-charge values. The descriptive churn figures above use all records because the contract, payment, and churn fields needed for those calculations are present.

The linked notebook contains exploratory model code. The separate statistical logistic regression did not converge, and the classifier comparison cells do not include saved evaluation outputs. The Flask and Docker files are deployment prototypes with incomplete entry points. For a local notebook rerun, point its CSV loader to the repository copy and install the Python dependencies in a clean environment. The original requirements file contains machine-specific paths.
