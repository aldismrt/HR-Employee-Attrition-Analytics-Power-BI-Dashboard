# 👥 HR Employee Attrition Analytics — Power BI Dashboard

A 3-page Power BI dashboard analyzing employee attrition patterns across demographics, compensation, and career factors, built to help HR teams understand why employees leave and which segments are most at risk.

<img width="989" height="545" alt="image" src="https://github.com/user-attachments/assets/77add5ee-7b31-4891-abce-389c6e40d392" />


---

## 📌 Project Overview

Employee attrition is a costly problem for any organization — hiring and training replacements is expensive, and losing experienced talent hurts productivity. This project analyzes an HR dataset to answer:

- What is the overall attrition rate, and which departments are most affected?
- Which employee demographics (age, gender, marital status, education) correlate with higher turnover?
- Does compensation, job level, or tenure influence whether an employee stays or leaves?
- Which specific job roles have the highest attrition risk?

The dashboard was built following an end-to-end BI workflow: data cleaning and feature engineering in Python, DAX measure development, and a 3-page interactive report covering Overview, Demographics, and Compensation & Career.

---

## 🗂️ Dataset

The dataset is a single flat table containing employee records with demographic, job, and satisfaction attributes.

| Field Group | Example Columns |
|---|---|
| **Demographics** | Age, Gender, MaritalStatus, Education, EducationField |
| **Job Info** | Department, JobRole, JobLevel, BusinessTravel |
| **Compensation** | MonthlyIncome, DailyRate, HourlyRate, StockOptionLevel, PercentSalaryHike |
| **Tenure** | YearsAtCompany, YearsInCurrentRole, YearsSinceLastPromotion, TotalWorkingYears |
| **Satisfaction** | JobSatisfaction, EnvironmentSatisfaction, WorkLifeBalance, JobInvolvement |
| **Target** | Attrition (Yes/No) |

**Rows:** 1,470 employees
**Source:** [IBM HR Analytics Employee Attrition & Performance – Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

---

## 🛠️ Tools & Skills Used

- **Power BI Desktop** — DAX measures, report design
- **DAX (Data Analysis Expressions)** — measures, calculated columns, custom sort ordering
- **Python (pandas)** — data cleaning and feature engineering prior to import

---

## ⚙️ Data Preparation

Before importing into Power BI, the raw dataset was cleaned and enriched using Python (pandas):

- **Dropped constant columns**: `EmployeeCount`, `Over18`, `StandardHours` — all had a single unique value across the dataset and added no analytical value.
- **AttritionFlag**: numeric 1/0 version of `Attrition` for easier aggregation.
- **AgeGroup**: banded into 18-24, 25-34, 35-44, 45-54, 55+.
- **IncomeBand**: banded into Low (<3K), Mid (3K-6K), High (6K-10K), Very High (10K+).
- **TenureGroup**: banded into 0-1, 2-4, 5-9, 10+ years.
- **Descriptive labels**: numeric 1-4/1-5 rating columns (JobSatisfaction, EnvironmentSatisfaction, WorkLifeBalance, Education) were mapped to readable text labels (e.g., "Low", "High", "Bachelor") for clearer visuals.

Since this is a single flat table (not a star schema), no relationship modeling was required — the focus shifted to measure design and categorical comparisons instead of time intelligence.

---

## 🧮 Key DAX Measures

```dax
Total Employees = COUNTROWS(Employees)

Attrition Count = CALCULATE(COUNTROWS(Employees), Employees[Attrition] = "Yes")

Attrition Rate % = DIVIDE([Attrition Count], [Total Employees])

Avg Monthly Income = AVERAGE(Employees[MonthlyIncome])

Avg Age = AVERAGE(Employees[Age])
```

📄 Full list of measures available in [`DAX_Measures_HR_Attrition.md`](DAX_Measures_HR_Attrition.md).

**Note on categorical sorting:** Fields like `AgeGroup`, `IncomeBand`, and `TenureGroup` are text bands (e.g., "18-24", "25-34") that don't sort correctly alphabetically. Hidden helper columns (`AgeGroupSort`, `IncomeBandSort`, `TenureGroupSort`) using `SWITCH()` were created and applied via Power BI's **Sort by Column** feature so all charts display bands in their logical order.

---

## 📊 Dashboard Pages

### 1. Overview
Company-wide KPIs (headcount, attrition rate, average income) and attrition breakdowns by department, age group, overtime status, and job satisfaction.

<img width="989" height="545" alt="image" src="https://github.com/user-attachments/assets/4fa92cc3-8b49-4d40-8b2a-679db5726579" />


### 2. Demographics
Workforce composition by gender, marital status, education, and age — alongside how attrition varies across these same demographic groups.

<img width="990" height="545" alt="image" src="https://github.com/user-attachments/assets/99b23d5e-1722-4041-8df1-f8720d1adb23" />


### 3. Compensation & Career
Income by job level, attrition by income band and tenure, attrition by job role, and a scatter chart comparing tenure vs. income across job levels.

<img width="993" height="550" alt="image" src="https://github.com/user-attachments/assets/50c75aac-c16a-4ae6-9379-586d023611f7" />


---

## 💡 Key Insights

**Overall Attrition**
- Out of **1,470 employees**, **237 have left the company**, for an overall attrition rate of **16.12%**.
- **Sales (20.6%)** has the highest departmental attrition, followed by **Human Resources (19.0%)** and **Research & Development (13.8%)**.
- Employees who work **overtime attrite at ~30%**, roughly **3x higher** than those who don't (~10%) — one of the strongest predictors in the dataset.
- Attrition drops sharply as **job satisfaction increases** — lowest satisfaction (level 1) shows the highest attrition rate.

**Demographics**
- **Single employees attrite at 25.53%** — more than double the rate of Married (12.48%) or Divorced (10.09%) employees.
- Gender shows a modest gap: **Male 17.01% vs. Female 14.80%**.
- The workforce skews young: **72% of employees are between 25-44 years old**, with the 55+ group being the smallest segment.
- Most employees hold a **Bachelor's degree (572 employees)**, with headcount decreasing steadily at higher education levels.

**Compensation & Career**
- Average monthly income rises consistently with job level, from **~2.8K at Level 1 to ~19.2K at Level 5**.
- **Low-income employees (<3K) attrite at 28.61%**, compared to just **8.90%** for those earning 10K+ — compensation is a clear retention driver.
- **New employees (0-1 year tenure) attrite at 34.88%**, dropping to **10.38%** for employees with 10+ years — early tenure is the highest-risk period.
- **Sales Representative** is the highest-risk job role at **39.76% attrition**, far above the next closest roles (Laboratory Technician 23.94%, Human Resources 23%).

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open `HR Attrition Analytics.pbix` in Power BI Desktop.
3. Data source path may need to be updated under **Transform Data → Data Source Settings** if the original file location differs.
4. Explore the report pages and slicers to filter by department or gender.

---

## 👤 Author

Built as part of a personal Power BI portfolio project to demonstrate DAX measure design, data cleaning with Python, and dashboard storytelling around a real-world HR analytics use case.

Feel free to connect or share feedback!
