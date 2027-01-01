# Telco Customer Churn Analysis — SaiKet Systems

End-to-end **Business Analysis Internship** project analyzing customer churn in the telecom dataset using Python (`pandas`, `numpy`, `matplotlib`, `seaborn`) in VS Code / Jupyter notebooks. Notebooks are portable on the cleaned CSV workflow without requiring a live SQL connection during execution.

- **Internship Organization:** SaiKet Systems
- **Mentor Review:** Yogesh Nimankar
- **Primary Dataset:** `Telco_Customer_Churn_Cleaned_PowerBI-v2.csv` (7,043 customer records, 25 standardized columns)
- **Repository:** `radhikagagare1681-netizen/saiket-telco-customer-churn-analysis`

---

## Project Deliverables

| Task | Notebook | Visual Deliverable | Status |
| :--- | :--- | :--- | :--- |
| **Tasks 1–2: Data Cleaning & Prep** | `Task_1_2_data_clean.ipynb` | Notebook-only (no separate PNG) | Completed & Verified |
| **Task 3: Exploratory Data Analysis** | `Task_3_EDA.ipynb` | `task3_eda_charts.png` | Completed & Verified |
| **Task 4: Customer Segmentation** | `Task_4_Customer_Segmentation.ipynb` | `task4_customer_segmentation.png` | Completed & Verified |
| **Task 5: Advanced Churn Analysis** | `Task_5_Advance_Analysis.ipynb` | `task5_advanced_churn.png` | Completed & Verified |

---

## Task Walkthrough & Screenshots

### Tasks 1–2 — Data Cleaning & Standardization (`Task_1_2_data_clean.ipynb`)
- **Overview:** Cleans raw telecom records, standardizes column names (`snake_case`), handles missing/blank billing values, and prepares helper flags (`churn_flag`, `tenure_group`, `senior_citizen_label`) for downstream analysis.

### Task 3 — Exploratory Data Analysis (`Task_3_EDA.ipynb`)
- **Overview:** Examines tenure and monthly charge distributions, churned vs. retained billing spread, and overall churn proportions.

![Task 3 EDA Charts](task3_eda_charts.png)

### Task 4 — Customer Segmentation (`Task_4_Customer_Segmentation.ipynb`)
- **Overview:** Groups customers into actionable cohorts based on tenure, billing, and retention behavior to prioritize outreach.

![Task 4 Customer Segmentation](task4_customer_segmentation.png)

### Task 5 — Advanced Churn Analysis (`Task_5_Advance_Analysis.ipynb`)
- **Overview:** Produces segment-wise summary tables (`customers`, `avg_monthly_charges`, `avg_total_charges`, `churn_rate_pct`) and dual-panel horizontal bar charts comparing churn rates by contract type and payment method.

![Task 5 Advanced Churn](task5_advanced_churn.png)

---

## Key Findings & Recommendations
- **Early Tenure (`0-12 months` — 47.44% churn):** Highest churn risk; focus on onboarding support and early retention touchpoints.
- **Contract Type (`Month-to-month` — 42.71% churn):** High churn relative to long-term plans; offer targeted incentives to move eligible users to 1-year or 2-year contracts.
- **Payment Method (`Electronic check` — 45.29% churn):** Elevated churn compared to auto-pay channels; encourage auto-debit adoption.
