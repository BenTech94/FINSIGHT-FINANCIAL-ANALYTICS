# FinSight Financial Analytics

## 1. Project Overview

Financial performance analysis for a Nigerian FMCG distribution case study covering 2024–2025. This project uses financial reporting and interactive dashboards to investigate why revenue growth did not translate into stronger profitability.

## 2. Business Problem

Management reported significant revenue growth but continued pressure on profit margins and weak profit before tax. The business needed clearer visibility into financial performance, expense drivers, and branch- and department-level cost efficiency.

## 3. Project Objectives

- Analyse monthly and year-over-year financial performance.
- Develop an interactive Profit & Loss reporting view.
- Identify major expense patterns and profitability pressures.
- Compare financial performance across branches and departments.
- Present evidence-based recommendations for management.

## 4. Tools & Technologies

- **Power BI** — financial dashboards and reporting
- **Power Query** — data preparation and transformation
- **DAX** — financial measures and time-intelligence calculations
- **Microsoft Excel** — source dataset and data dictionary

## 5. Project Deliverables

- Executive financial dashboard
- Profit & Loss reporting view
- Expense and performance analysis views
- Source Excel workbook and data dictionary
- Dashboard screenshots

## 6. Dashboard Preview

![Dashboard overview](images/dashboard-overview.png)

| Profit & Loss | Expense analysis | Performance analysis |
|---|---|---|
| ![Profit and loss](images/profit-and-loss.png) | ![Expense analysis](images/expense-analysis.png) | ![Performance analysis](images/performance-analysis.png) |

## 7. Key Financial Findings

| Metric | Reported result |
|---|---:|
| Revenue | ₦3.56bn |
| Revenue growth | 52.63% |
| Gross profit | ₦487.06m |
| Gross margin | 13.67% |
| Operating expenses | ₦2.47bn |
| Profit before tax | -₦2.07bn |

*Figures are reported from the supplied dashboard.*

## 8. Key Observations & Recommendations

**Key observations**

- Revenue growth did not translate into healthy profitability.
- The reported operating expense level is substantial relative to gross profit.
- Negative profit before tax indicates a need for closer cost and margin monitoring.

**Recommendations**

1. Review major operating expense accounts and investigate material increases.
2. Compare branch and department cost performance to identify efficiency opportunities.
3. Monitor revenue, gross margin, operating expenses and profit together in monthly management reviews.

## 9. Skills Demonstrated

- Financial statement and Profit & Loss analysis
- KPI definition and financial performance measurement
- Data cleaning and transformation
- Star-schema data modelling
- DAX measure development and time-based analysis
- Interactive dashboard design and data visualisation
- Expense and profitability analysis
- Business insight communication and recommendation development

## 10. Conclusion

The analysis highlights the importance of monitoring profitability and operating costs alongside revenue growth. The dashboard provides a structured view of financial performance to support management review and further investigation.

## Dataset & Data Model

The source workbook is available in [`data/`](data/). It contains approximately 4,500 financial transaction records, account information, department, branch and cost-centre dimensions, a data dictionary and the case-study brief.

The intended model uses `FactFinancialTransactions` as the central fact table, supported by `DimAccount`, `DimDepartment`, `DimBranch` and `DimCostCentre`. A date table is intended to be created in Power BI and related to the transaction date.

## Repository Structure

```text
FinSight-Financial-Analytics/
├── README.md
├── data/
│   └── FinSight_Financial_Analytics_Project.xlsx
└── images/
    ├── dashboard-overview.png
    ├── profit-and-loss.png
    ├── expense-analysis.png
    └── performance-analysis.png
```

## Note

This repository includes the Excel case-study workbook and dashboard screenshots. The Power BI `.pbix` file is not included. Add it if available and approved for public sharing. Confirm that the source dataset may be shared publicly before publishing.
