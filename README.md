
# Customer Churn Analysis
### Telecommunications Customer Retention | Data Analytics Portfolio Project

**Tools:** Google Sheets | Tableau Public | Google Docs

## Project Overview
This project analyzes customer churn across 7,043 telecommunications customers to identify patterns associated with customer attrition and develop data-driven customer retention strategies.

## Business Problem
Customer churn negatively impacts revenue, profitability, and long-term business growth. This project explores which customer segments experience higher churn rates and identifies potential opportunities to improve customer retention.

## Tools Used
- Google Sheets
- Tableau Public
- Google Docs

## Technical Skills
- Data Cleaning and Preparation
- Exploratory Data Analysis (EDA)
- Calculated Fields
- Customer Segmentation
- KPI Development
- Data Visualization
- Dashboard Development
- Business Analysis

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Overall Churn Rate | 26.54% |

## Data Cleaning and Preparation
- Validated 7,043 unique customer records.
- Checked for missing and inconsistent values.
- Converted TotalCharges into numeric values.
- Created customer tenure groups.
- Created monthly charge bands.
- Cross-validated analytical results between Google Sheets and Tableau.

## Key Findings

| Customer Segment | Churn Rate |
|---|---:|
| New Customers (0–3 months) | 56.21% |
| Electronic Check Users | 45.29% |
| Month-to-Month Customers | 42.71% |
| Fiber Optic Customers | 41.89% |
| Customers Paying Over $80 | 33.98% |

Additional findings:
- Long-term customers experienced a churn rate of only 9.51%.
- Two-year contract customers experienced a churn rate of 2.83%.
- Churned customers paid an average of $74.44 per month compared with $61.27 for retained customers.

## Business Recommendations
- Implement targeted onboarding programs for new customers.
- Test incentives for longer-term contracts.
- Review pricing and service value for higher-paying customers.
- Investigate electronic check payment experiences and test automatic payment incentives.
- Investigate service quality and customer satisfaction among fiber optic subscribers.

## Interactive Tableau Dashboard
[View Tableau Dashboard](https://public.tableau.com/views/CustomerChurnAnalysisDashboard_17971310427870/CustomerChurnAnalysisDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
### Dashboard Preview

![Customer Churn Tableau Dashboard](dashboards/Tableau_Dashboard.png)

[View all dashboard visualizations](dashboards/)

The dashboard includes four KPIs and five visualizations exploring churn by tenure, contract type, payment method, internet service, and monthly charges.

## Project Deliverables

| Deliverable | Description |
|---|---|
| [Raw Dataset](data/Telco_Customer_Churn_Raw.csv) | Original customer churn data |
| [Cleaned Dataset](data/Telco_Customer_Churn_Cleaned.csv) | Validated and prepared customer data |
| [Analysis Workbook](analysis/Customer_Churn_Analysis.xlsx) | Data cleaning, calculations, and exploratory analysis |
| [Dashboard Visualizations](dashboards/) | Google Sheets and Tableau dashboards |
| [Project Case Study (PDF)](documentation/Customer_Churn_Portfolio.pdf) | Complete methodology, findings, and business recommendations |
| [Project Case Study (Word)](documentation/Customer_Churn_Portfolio.docx) | Editable project documentation |

## Dataset Source

- **Dataset:** Telco Customer Churn
- **Industry:** Telecommunications
- **Total Records:** 7,043
- **Target Variable:** Churn (Yes/No)
- **Purpose:** Educational and data analytics portfolio project
- **Source:** [Telco Customer Churn – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Conclusion
This project demonstrates the ability to transform raw customer data into actionable business insights through data cleaning, exploratory analysis, visualization, and business recommendations.

The findings highlight opportunities to improve customer retention through targeted business strategies. Observed relationships do not necessarily establish causation, and further investigation and testing are recommended.
