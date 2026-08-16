# Telco Customer Churn Analysis

A data analysis and dashboard project exploring customer churn for a telecom provider — identifying who is leaving, why, and how much revenue is at risk.

---

## 📊 Project Overview

This project analyzes customer-level data from a telecom company to understand churn behavior and its business impact. The analysis covers customer demographics, account/contract details, subscribed services, billing information, and churn status, and is summarized in an interactive dashboard with three views: **Executive Overview**, **Churn Deep Dive**, and **Customer Value**.

**Headline metrics:**

| Metric | Value |
|---|---|
| Total Customers | 7,043 |
| Churn Rate | 26.54% |
| Total Monthly Revenue | $456.1K |
| Revenue at Risk (from churned customers) | $139.1K |
| ARPU (Average Revenue Per User) | $64.76 |
| CLTV (Customer Lifetime Value) | $16.06M |

---

## 🗂️ Dataset

**File:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`
**Rows:** 7,043 customers
**Columns:** 21

| Column | Description |
|---|---|
| `customerID` | Unique customer identifier |
| `gender` | Male / Female |
| `SeniorCitizen` | 1 = senior citizen, 0 = not |
| `Partner`, `Dependents` | Household status (Yes/No) |
| `tenure` | Months the customer has stayed with the company |
| `PhoneService`, `MultipleLines` | Phone plan details |
| `InternetService` | DSL, Fiber optic, or No |
| `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies` | Subscribed add-on services |
| `Contract` | Month-to-month, One year, Two year |
| `PaperlessBilling` | Yes/No |
| `PaymentMethod` | Electronic check, Mailed check, Bank transfer (automatic), Credit card (automatic) |
| `MonthlyCharges` | Current monthly charge ($) |
| `TotalCharges` | Total amount charged to date ($) |
| `Churn` | Target variable — Yes/No |

**Derived field used in the dashboard:**
- `tenur_categ` — tenure bucketed into `0-12 Months`, `13-24 Months`, `25-48 Months`, `+49 Months`

---

## 📈 Dashboard

An interactive report (Power BI style) with slicers for `Contract` and `tenur_categ`, spread across three pages:

1. **Executive Overview** — total customers, revenue, churn rate, ARPU, and breakdowns of customers by churn status, contract type, and tenure bucket, plus monthly charges by churn.
2. **Churn Deep Dive** — churn rate segmented by internet service type, contract type, and payment method.
3. **Customer Value** — active customers, MRR, CLTV, lifetime revenue at risk, profit estimate, and CLTV broken down by churn status and contract type.

---

## 🔑 Key Findings

- **Churn rate is 26.5%** — roughly 1 in 4 customers leave.
- **Month-to-month contracts drive churn**: they account for ~75% of all churned customers, vs. only ~5–11% combined for one/two-year contracts.
- **Fiber optic customers churn far more** (41.9%) than DSL (19.0%) or no-internet customers (7.4%) — pointing to possible pricing or service-quality issues on the fiber tier.
- **Electronic check users churn the most** among payment methods, well above automatic payment methods (bank transfer/credit card), suggesting payment friction correlates with churn.
- **New customers are at highest risk**: churn is concentrated in the 0–12 month tenure bucket, while long-tenured customers (49+ months) are the most loyal segment.
- **Revenue exposure**: churned customers represent $139.1K of monthly revenue (30.5% of total), and long-term contracts hold the highest CLTV, reinforcing the value of contract upgrades.

---

## 💡 Suggested Actions

- Incentivize month-to-month customers to migrate to annual contracts (discounts, loyalty perks).
- Investigate fiber optic service quality/pricing to address its outsized churn rate.
- Encourage a shift away from electronic check toward automatic payment methods.
- Focus retention efforts on customers in their first 12 months (onboarding experience, early check-ins, welcome offers).

---

## 🛠️ Tools & Method

- **Data source:** IBM Sample Telco Customer Churn dataset
- **Analysis/dashboard:** Built as a BI report (Power BI-style visuals: KPI cards, donut/pie charts, bar charts, and a matrix table) with interactive slicers for contract type and tenure category

---

## 📁 Repository Structure

```
├── WA_Fn-UseC_-Telco-Customer-Churn.csv   # Customer-level churn dataset (7,043 rows)
└── README.md                              # This file
```

---

## 📌 Definitions

- **ARPU** — Average Revenue Per User = Total Monthly Revenue ÷ Total Customers
- **CLTV** — Customer Lifetime Value, an estimate of total revenue expected from a customer over their relationship with the company
- **MRR** — Monthly Recurring Revenue
- **Revenue at Risk** — Monthly revenue attributable to customers who have already churned
