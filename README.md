# Insurance Policy Analytics

An end-to-end insurance analytics project completed as part of an ExcelR project bootcamp. The same insurance dataset is analysed across **Microsoft Excel, Tableau, Power BI, and MySQL**—from data preparation and KPI analysis to dashboards and SQL-based business questions.

> **Project status:** Portfolio documentation and dashboard previews are included. Business findings should be added only after the KPI outputs have been checked and reconciled across the tools.

## Project Overview

The project explores customer, policy, claim, and payment information to answer business questions about policy performance, customer participation, claims, premiums, and policy expiry trends.

### Business questions covered

The supplied KPI question document contains 21 questions, covering:

- Total customers and total policies
- Total claim amount
- Average coverage amount and average premium amount
- Active policy percentage and policy-status distribution
- Active-to-inactive policy ratio
- Policy counts by age group and gender
- Policy-type comparisons, including Auto and Health
- Average premium growth, its direction, and the highest-to-lowest growth-rate difference
- Year-wise policy end trend from 2016 to 2034

The SQL work also includes additional analysis queries on claim amount, claim frequency, average claim amount, claim denial and approval rates, age-group claim analysis, premium contribution, and policy duration.

## Tools & Technologies

| Tool | Use in this project |
|---|---|
| Microsoft Excel | Data cleaning, KPI calculations, analysis, and dashboard |
| Tableau | Interactive visual analysis and dashboards |
| Microsoft Power BI | Data modelling, KPI reporting, and dashboard |
| MySQL | SQL queries for KPI answers and additional business analysis |

## Project Workflow

1. **Excel:** Prepare and clean the source data, calculate KPIs, and build the Excel dashboard.
2. **Tableau:** Use the prepared data to create visual analysis and dashboards.
3. **Power BI:** Build the data model, measures, and interactive report.
4. **SQL:** Answer the business questions with queries and perform additional analysis.

## Dataset

The source workbook is stored in `Dataset/Policy_Data.xlsx`.

The project data is organised into these subject areas:

- Customer Information
- Policy Details
- Claims
- Payment History
- Additional Fields

The processed Excel workbook is stored separately in `01_Excel/`. The original source workbook is retained in `Dataset/` so the source and prepared workbooks are not confused.

## Dashboard Previews

### Excel Dashboard

![Excel Insurance Dashboard](Dashboard_Screenshots/Excel/Screenshot%202026-12-18%20011424.png)

### Tableau Dashboard

![Tableau Insurance Dashboard](Dashboard_Screenshots/Tableau/Screenshot%202026-12-18%20011918.png)

### Power BI Dashboard

![Power BI Insurance Dashboard](Dashboard_Screenshots/PowerBI/Screenshot%202026-12-18%20011543.png)

## Repository Structure

```text
Insurance-Policy-Analytics/
│
├── Dataset/
│   └── Policy_Data.xlsx
│
├── 01_Excel/
│   └── Insurance_Dashboard_and_Cleaned_Data.xlsx
│
├── 02_Tableau/
│   └── Insurance_Analytics_Tableau.twbx
│
├── 03_PowerBI/
│   └── Insurance_Analytics_PowerBI.pbix
│
├── 04_SQL/
│   └── Insurance_KPI_and_Analysis_Queries.sql
│
├── Documentation/
│   ├── KPI_Business_Questions.docx
│   └── Project_Timeline_and_Reference.pptx
│
├── Dashboard_Screenshots/
│   ├── Excel/
│   ├── Tableau/
│   └── PowerBI/
│
└── README.md
```

## How to Explore

- Open the Excel workbook in Microsoft Excel to review the prepared data, KPI analysis, and dashboard.
- Open the `.twbx` packaged workbook in Tableau Desktop or Tableau Public (where supported).
- Open the `.pbix` report in Power BI Desktop.
- Open the `.sql` file in MySQL Workbench and run the queries against a database loaded with the project tables.
- View the dashboard preview images in `Dashboard_Screenshots/`.

## Documentation

- `Documentation/KPI_Business_Questions.docx` — the KPI questions provided for the project.
- `Documentation/Project_Timeline_and_Reference.pptx` — project schedule and reference material.

## Data Privacy

The source dataset may contain customer-related fields. This repository should remain **private** unless the data has been reviewed and anonymised appropriately. Do not publish personally identifiable customer information.

## Notes

- The Tableau workbook is a packaged `.twbx` file and contains its packaged Tableau data extract.
- Dashboard previews are provided as image files; the original editable reports are available in their respective tool folders.
- KPI values and business recommendations are intentionally not stated here until they have been validated against the underlying data and calculations.
