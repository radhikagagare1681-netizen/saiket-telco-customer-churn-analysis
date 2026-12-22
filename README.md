# Telco Customer Churn Analysis — SaiKet Systems Internship

End-to-end Business Analysis project on the **Telco Customer Churn** dataset (**7,043 rows, 25 columns**) completed as part of the **SaiKet Systems Business Analysis Internship**. Built using Python in Google Colab (`pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`).

## Project Structure

```text
├── data/
│   └── Telco_Customer_Churn_Cleaned_PowerBI-v2.csv
└── charts/
    └── task5_advanced_churn.png
```

## Task-wise Overview

- **Dataset Understanding & Data Cleaning Pipeline**
  - Loaded the raw dataset, inspected shape, columns, data types, missing values, and duplicates.
  - Standardized column names (`snake_case`), converted `total_charges` to numeric (`0.0` for missing/non-numeric entries), removed duplicates, and created `churn_flag`, `senior_citizen_label`, and `tenure_group`.
- **Exploratory Data Analysis**
  - Generated summary statistics and visual distributions for numerical/categorical features and churn vs. non-churn proportions.
- **Tenure Segmentation Visualization**
- ### Task 4: Customer Segmentation
![Task 4 Customer Segmentation](Customer_segmentation.png)
  - Built interactive Plotly visualizations: donut chart for customer distribution by tenure (`0-12 months`, `13-36 months`, `37+ months`) and clustered bar chart comparing average monthly charges and churn rate.
- **Advanced Churn Breakdown**
  - Analyzed customer counts, average monthly/total charges, and churn rates across `tenure_group`, `contract`, `payment_method`, `senior_citizen_label` / `senior_citizen`, and `gender`.
  - Exported `task5_advanced_churn.png`.

## Key Findings

- **Tenure risk:** Early-tenure customers (`0-12 months`) show substantially higher churn than long-tenure customers (`37+ months`).
- **Contract impact:** Month-to-month contracts experience much higher churn than one-year or two-year contracts.
- **Payment & segments:** Electronic check users and senior citizens exhibit elevated churn rates relative to automated payment methods and non-senior segments.

## Deliverables & Submission

- Modular Google Colab notebooks for data cleaning, EDA, segmentation, and advanced analysis
- Cleaned dataset (`Telco_Customer_Churn_Cleaned_PowerBI-v2.csv`) and exported visualizations
- LinkedIn walkthrough video tagging **SaiKet Systems** (`#saiketsystems #saiket #saiketsys #SaiketSystemsJourney #SaiketProjects`)
