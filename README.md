# Retail Product Catalog Intelligence & Data Quality Automation

## Project Overview

Retail catalogues contain product specifications, pricing, Bills of Materials (BOM), and product modifications. Inconsistent or incorrect catalogue information can affect product accuracy and the customer experience.

This project simulates a retail catalogue quality-assurance workflow using synthetic cabinet catalogue data. It compares vendor specifications against application catalogue observations, identifies data-quality issues, stores the results in PostgreSQL, and presents actionable insights through Power BI dashboards.

## Business Objectives

- Validate product dimensions, pricing, and finishes against expected specifications.
- Identify missing and additional product modifications (MODs).
- Detect missing BOM components and quantity mismatches.
- Identify duplicate SKU records.
- Measure overall catalogue quality and identify frequently affected products.
- Present validation results through interactive dashboards.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data preparation and validation |
| Pandas & NumPy | Data manipulation and synthetic data generation |
| PostgreSQL | Data storage and SQL analysis |
| SQLAlchemy | Python–PostgreSQL connectivity |
| Power BI | Interactive dashboards and reporting |
| Google Colab | Python development environment |
| GitHub | Version control and project portfolio |

## Project Architecture

1. **Data Generation:** Created synthetic vendor specifications and application catalogue observations for 200 unique SKUs.
2. **Data Exploration:** Examined missing values, duplicate records, and invalid data.
3. **Specification Validation:** Compared expected and actual dimensions, pricing, and finishes.
4. **MOD Validation:** Identified missing, additional, and correct modifications.
5. **BOM Validation:** Identified missing components, additional components, and quantity mismatches.
6. **Python Validation Functions:** Developed reusable functions to perform catalogue quality checks.
7. **PostgreSQL Analysis:** Stored datasets and developed SQL views for consolidated validation and KPI reporting.
8. **Power BI Dashboard:** Built interactive reports for catalogue quality monitoring and SKU-level defect investigation.

## Dataset Overview

The project uses synthetic data representing:

- 200 unique SKUs.
- 201 application records, including a duplicate SKU record.
- 400 expected MOD records.
- 396 actual MOD records.
- 400 expected BOM records.
- 395 actual BOM records.

Intentional data-quality issues were introduced to simulate real-world validation scenarios, including dimension mismatches, pricing differences, missing finishes, missing and additional MODs, and BOM quantity discrepancies.

**Note:** All datasets are synthetic and created for portfolio and learning purposes. They do not contain actual employer or customer data.

## Key Findings

The completed validation analysis identified:

| Metric | Result |
|---|---:|
| Total unique SKUs | 200 |
| Passed SKUs | 138 |
| Failed SKUs | 62 |
| Catalogue pass rate | 69% |
| Catalogue failure rate | 31% |

Additional analysis identified duplicate application records and validation issues across specifications, MODs, and BOM components.

## Power BI Dashboard

The report contains two pages:

### 1. Catalogue Quality Overview
- Total SKU KPI.
- Passed and failed SKU KPIs.
- Catalogue pass percentage.
- PASS vs FAIL distribution.
- Failed validation checks by category.

### 2. SKU-Level Analysis
- SKU-level validation details.
- Quality status and validation category slicers.
- Base, Wall, and Tall cabinet comparisons.
- Failed validation investigation.
- Duplicate application record analysis.

## Repository Structure

```text
Retail-Intelligence--Catalog-systems/
├── data/
├── notebooks/
├── sql/
├── src/
├── reports/
│   ├── sql_analytics/
│   └── screenshots/
├── powerbi/
├── tests/
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Explore the Project

1. Start with the numbered notebooks in the `notebooks/` directory.
2. Review the Python validation logic and generated reports.
3. Explore the SQL queries and validation views in `sql/`.
4. Open the Power BI report in `powerbi/` to explore the interactive dashboards.
5. Review the dashboard screenshots in `reports/screenshots/`.

Database credentials are not included in this repository. A separately configured PostgreSQL connection is required to reproduce the database-connected workflow.

## Business Value

This project demonstrates how structured data validation, SQL analysis, and business intelligence reporting can help identify catalogue inconsistencies, monitor product data quality, and prioritise issues requiring investigation.

## Disclaimer

This is an independent portfolio project built using synthetic data. It is not an official project of any retailer, vendor, or software provider.
