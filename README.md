# 📊 Data Jobs Dashboard using Power BI

An interactive Power BI report exploring **479K data-related job postings from 2024**. It helps job seekers compare roles by demand, pay and working conditions.

![Data Jobs Dashboard](./images/dashboard.png)

## 🎯 Questions This Dashboard Answers

- Which data roles have the most job postings?
- How do median yearly and hourly salaries differ between roles?
- How did the number of postings change during 2024?
- For a given role, where are the jobs, which platforms list them, and what do they offer?

## 🖥️ Report Pages

### 1. Overview

A high-level view of the data job market.

| Visual | What it shows |
|---|---|
| KPI cards | Job count, average job rating based on salary, median yearly salary and median hourly salary |
| Line chart | Job postings over time, with a date range slider |
| Scatter plot | Median hourly vs median yearly salary by job title |
| Bar chart | Job postings by job title |
| Table | Job count, salary medians and trend sparklines per title |

A **Job Title** slicer filters the page, and a button drills through to the selected role.

### 2. Job Title Drill Through

A detailed profile of a single role (Data Scientist shown below).

![Job Title Drill Through](./images/drill.png)

| Visual | What it shows |
|---|---|
| Gauges | Yearly and hourly salary within the minimum-to-maximum range |
| Donut charts | Share of postings offering work from home, not mentioning a degree, and offering health insurance |
| Map | Geographic distribution of job postings |
| Bar chart | Job platforms by posting count |
| Treemap | Job schedule type (full-time, contractor, internship and more) |


## 🛠️ Power BI Features Used

- Drill-through page with back navigation
- Slicers and a date range control
- KPI cards, gauges, donut charts, treemap and Azure Maps
- Scatter, line and bar charts
- Table with conditional formatting, data bars, sparklines and expandable rows
- Consistent card-based layout and colour theme

## 🚀 How to Use

1. Clone or download this repository.
2. Open the `.pbix` file in [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop).
3. Choose a **Job Title** from the slicer.
4. Click **Drill Through to Job Title** (use `Ctrl` + click in Power BI Desktop).
5. Use the back arrow to return to the overview.

## 📁 Repository Structure

```
├── images/
│   ├── dashboard.png
│   └── drill.png
├── Data_Jobs_Dashboard.pbix
└── README.md
```
