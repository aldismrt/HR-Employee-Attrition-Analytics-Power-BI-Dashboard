# DAX Measures — HR Attrition Analytics (Power BI)

Full reference of DAX measures & calculated columns for the `HR_Employee_Attrition_enriched.xlsx` dataset (single table: `Employees`, 1,470 rows).

---

## 0. Data Model Notes

Unlike a typical star-schema project, this dataset is a **single flat table** — there are no relationships to configure and no date table, since the data doesn't include transactional/time-series records (it's a snapshot of current employees).

Before creating measures, make sure numeric rating columns are **not** auto-summed by default:

- Select each of the following columns → **Column tools → Summarization → Don't summarize**:
  `Education`, `EnvironmentSatisfaction`, `JobInvolvement`, `JobLevel`, `JobSatisfaction`, `PerformanceRating`, `RelationshipSatisfaction`, `StockOptionLevel`, `WorkLifeBalance`

These are rating/category codes (e.g., 1–4), not values that make sense to sum.

---

## 1. Calculated Columns (pre-built in Python, for reference)

The following columns were engineered in Python (pandas) before import. They're listed here since they're referenced throughout the measures and visuals below.

```dax
-- Already present in the source file; DAX equivalents shown for reference

AttritionFlag = IF(Employees[Attrition] = "Yes", 1, 0)

AgeGroup =
SWITCH(
    TRUE(),
    Employees[Age] < 25, "18-24",
    Employees[Age] < 35, "25-34",
    Employees[Age] < 45, "35-44",
    Employees[Age] < 55, "45-54",
    "55+"
)

IncomeBand =
SWITCH(
    TRUE(),
    Employees[MonthlyIncome] < 3000, "Low (<3K)",
    Employees[MonthlyIncome] < 6000, "Mid (3K-6K)",
    Employees[MonthlyIncome] < 10000, "High (6K-10K)",
    "Very High (10K+)"
)

TenureGroup =
SWITCH(
    TRUE(),
    Employees[YearsAtCompany] < 2, "0-1 yrs",
    Employees[YearsAtCompany] < 5, "2-4 yrs",
    Employees[YearsAtCompany] < 10, "5-9 yrs",
    "10+ yrs"
)
```

---

## 2. Sort Helper Columns

Banded text fields like `AgeGroup`, `IncomeBand`, and `TenureGroup` don't sort correctly alphabetically (e.g., "10+ yrs" would sort before "2-4 yrs"). These hidden helper columns fix that via Power BI's **Sort by Column** feature.

```dax
AgeGroupSort =
SWITCH(
    Employees[AgeGroup],
    "18-24", 1,
    "25-34", 2,
    "35-44", 3,
    "45-54", 4,
    "55+", 5
)

IncomeBandSort =
SWITCH(
    Employees[IncomeBand],
    "Low (<3K)", 1,
    "Mid (3K-6K)", 2,
    "High (6K-10K)", 3,
    "Very High (10K+)", 4
)

TenureGroupSort =
SWITCH(
    Employees[TenureGroup],
    "0-1 yrs", 1,
    "2-4 yrs", 2,
    "5-9 yrs", 3,
    "10+ yrs", 4
)
```

**Setup:** select `AgeGroup` column → *Column tools → Sort by column* → choose `AgeGroupSort`. Repeat for `IncomeBand` → `IncomeBandSort` and `TenureGroup` → `TenureGroupSort`.

---

## 3. Core Measures

```dax
Total Employees = COUNTROWS(Employees)

Attrition Count =
CALCULATE(
    COUNTROWS(Employees),
    Employees[Attrition] = "Yes"
)

Attrition Rate % = DIVIDE([Attrition Count], [Total Employees])

Avg Monthly Income = AVERAGE(Employees[MonthlyIncome])

Avg Age = AVERAGE(Employees[Age])

Avg Years At Company = AVERAGE(Employees[YearsAtCompany])
```

> **Note:** `Attrition Rate %` is a *rate* measure, not an additive value — avoid using it in pie/donut charts, since Power BI would sum the percentages across slices in a way that's not meaningful. Use bar/column charts instead, where the measure recalculates correctly per category through filter context.

---

## 4. Demographic Measures

```dax
Male Count =
CALCULATE([Total Employees], Employees[Gender] = "Male")

Female Count =
CALCULATE([Total Employees], Employees[Gender] = "Female")

Single Attrition Rate % =
CALCULATE([Attrition Rate %], Employees[MaritalStatus] = "Single")
```

---

## 5. Compensation & Career Measures

```dax
Avg Income by Job Level = AVERAGE(Employees[MonthlyIncome])
-- (used directly with JobLevel on the axis; no special DAX needed)

High Risk Employees =
CALCULATE(
    [Total Employees],
    Employees[OverTime] = "Yes",
    Employees[JobSatisfaction] <= 2
)

Avg Tenure = AVERAGE(Employees[YearsAtCompany])
```

---

## Dashboard Pages Reference

| Page | Key Visuals |
|---|---|
| **1. Overview** | KPI cards (Total Employees, Attrition Count, Attrition Rate %, Avg Monthly Income), Attrition Rate % by Department, by OverTime, by AgeGroup, by JobSatisfaction |
| **2. Demographics** | Gender & Marital Status distribution (donut), Total Employees by AgeGroup / EducationLabel, Attrition Rate % by Gender / MaritalStatus |
| **3. Compensation & Career** | Avg Monthly Income by JobLevel, Attrition Rate % by IncomeBand / TenureGroup / JobRole, Scatter chart: Tenure vs Monthly Income by Job Level |

## Formatting Notes

- `Attrition Rate %` must be manually set to **Percentage** format (select the measure → Measure tools → Format → Percentage) since `DIVIDE()` returns a decimal (0.1612) rather than a formatted percentage (16.12%).
- Use **slicers** (Department, Gender) rather than clicking directly on chart bars for filtering, to avoid accidental cross-filtering that changes the KPI cards unexpectedly.
- When building scatter charts, always populate the **Legend** field (e.g., JobRole or JobLevel) — without it, all data points collapse into a single aggregated point.
