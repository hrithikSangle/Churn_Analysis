# Customer Churn Analysis

Exploratory analysis of subscription churn using Python, SQLite and Pandas.

## Objective
Identify who churns, which plans are most affected, and how much revenue is at risk, using customer, subscription and support data.

## Dataset
Three tables loaded from an Excel file into SQLite:

| Table | Key columns |
|---|---|
| `db_customer` | customerid, name, country, state, gender, dob |
| `db_subscription` | subscription_type, plan_type, contract_type, monthly_charges, cancellation_date, cltv, churn_score |
| `db_support` | complaint_date, escalations, csat_score |

21 customers and 9 support records.

## Tools
Python · Pandas · NumPy · Matplotlib · Seaborn · SQLite · Jupyter Notebook

## Process
1. **Load:** Excel sheets → SQLite tables → Pandas DataFrames
2. **Clean:**
   - renamed columns and dropped empty ones
   - converted date columns to datetime
   - standardised gender (`Men/Women` → `Male/Female`)
   - filled missing `country` from `state`
3. **Feature engineering:** `churn_flag`, `tenure_days`, `complaint_count`, `churn_risk` (low / med / high from `churn_score`)
4. **Merge:** deduplicated support records (one row per customer) before joining. The first join inflated 21 rows to 23; after the fix the result is 21 rows.
5. **Analyse and visualise:** KPIs, pivot tables, correlation heatmap, trend and distribution charts

## Key results

| Metric | Value |
|---|---|
| Churn rate | 28.57% |
| Retention rate | 71.43% |
| ARPU (avg monthly charges) | 18.85 |
| Revenue at risk (monthly charges of churned users) | 73.94 |
| Escalation rate | 19.05% |
| Avg complaints per user | 0.43 |

**Churn by plan**

| Plan | Customers | Churn rate |
|---|---|---|
| Basic | 5 | 60.00% |
| Standard | 9 | 22.22% |
| Premium | 7 | 14.29% |

## Insights
- Basic plan customers churn at over 4x the rate of Premium customers.
- Escalated complaints show a strong correlation with churn (r = 0.77).
- **Caveat:** the dataset has only 21 customers, so these findings are indicative, not statistically conclusive.

## Charts
![Churn rate by plan](images/churn_by_plan.png)
![Correlation heatmap](images/heatmap.png)

## Repository structure
```
churn-analysis/
├── README.md
├── Churn_Analysis.ipynb
├── requirements.txt
├── data/
│   ├── customer_churn_data_raw.xlsx
│   └── exported_churn_data.csv
└── images/
```

## How to run
```bash
git clone https://github.com/hrithikSangle/churn-analysis.git
cd churn-analysis
pip install -r requirements.txt
jupyter notebook Churn_Analysis.ipynb
```
Place `customer_churn_data_raw.xlsx` in the same folder as the notebook (or update the path in the first code cell). The notebook builds `customer_churn.db` from it.

## Author
**Hrithik Sangle**
[LinkedIn](https://linkedin.com/in/hrithik-sangle-990b32205) · [GitHub](https://github.com/hrithikSangle)

<!-- If this project follows a course or tutorial, add a "Credits" line here crediting the author. -->
