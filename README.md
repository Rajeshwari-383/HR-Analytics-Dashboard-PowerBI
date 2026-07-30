# 📊 HR Analytics Dashboard (Power BI)

An interactive HR Analytics Dashboard built using Microsoft Power BI to analyze employee attrition, workforce demographics, department-wise performance, and salary trends.

## Dashboard Preview

![Dashboard](Images/dashboard.png)

---

## Project Overview

This dashboard helps HR teams understand employee attrition by analyzing:

- Total Employees
- Active Employees
- Attrition Count
- Attrition Rate
- Average Age
- Average Experience
- Department-wise Employee Count
- Attrition by Department
- Attrition by Salary Slab
- Attrition by Gender
- Age Group Distribution
- Job Role vs Job Satisfaction
- Experience vs Attrition Trend

---

## KPIs

| KPI | Value |
|------|------:|
| Total Employees | 1417 |
| Active Employees | 1000 |
| Attrition Count | 231 |
| Attrition Rate | 16.3% |
| Average Age | 37 |
| Average Experience | 10 Years |

---

## Tools Used

- Microsoft Power BI
- Power Query
- DAX
- Data Modeling
- Excel/CSV

---

## Features

✔ Interactive Department Filter

✔ Age Group Filter

✔ Dynamic KPIs

✔ Drill-down Analysis

✔ Attractive UI Design

✔ Department-wise Analysis

✔ Salary Analysis

✔ Gender Analysis

---

## Dataset

The dataset contains employee information including:

- Employee ID
- Age
- Gender
- Department
- Job Role
- Salary
- Education
- Experience
- Attrition
- Job Satisfaction

---

## DAX Measures Used

```DAX
Total Employees = COUNT(Employee[EmployeeID])

Active Employees =
CALCULATE(
COUNT(Employee[EmployeeID]),
Employee[Attrition]="No"
)

Attrition Count =
CALCULATE(
COUNT(Employee[EmployeeID]),
Employee[Attrition]="Yes"
)

Attrition Rate =
DIVIDE([Attrition Count],[Total Employees])

Average Age =
AVERAGE(Employee[Age])

Average Experience =
AVERAGE(Employee[YearsAtCompany])
```

## Insights

- Operations department has the highest employee count.
- Highest attrition occurs in the Operations department.
- Employees with lower salaries show higher attrition.
- Employees aged 26–35 form the largest workforce.
- Male employees account for a higher percentage of attrition.

## Future Improvements

- Predictive Attrition using Machine Learning
- Power BI Service Deployment
- Employee Performance Dashboard
- Recruitment Dashboard
- Workforce Planning Dashboard

## Author

**Rajeshwari**
