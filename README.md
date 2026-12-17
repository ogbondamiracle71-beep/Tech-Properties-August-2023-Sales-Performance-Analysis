# Tech Properties: August 2023 Sales Performance Analysis

An Excel-based analysis of lead-to-sale conversion for **Tech Properties**, a real estate company specializing in land and property sales across Nigeria. The project examines August 2023 sales data to understand what drives conversion and where the sales funnel can be improved.

**Tools:** Microsoft Excel · Power Query · PivotTables · Correlation Analysis

---

## Table of Contents

- [Background](#background)
- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Limitations](#limitations)
- [Repository Structure](#repository-structure)
- [How to Use This Project](#how-to-use-this-project)
- [Author](#author)

---

## Background

Tech Properties continuously monitors monthly sales performance to understand growth trends and market responsiveness. Leads are generated, assigned to salespersons, and may be invited to property inspections before converting into paid sales.

## Problem Statement

There was an initial concern about a noticeable decline in property and land sales in August 2023, inconsistent with general sales trends. This analysis was carried out to identify root causes and guide strategic decisions.

## Objectives

Assess the effect of each of the following on the **conversion rate (CR)**:

1. Date (week of the month)
2. Location (state)
3. Product type
4. Gender of the client
5. Inspection program attendance

## Dataset

- **File:** `sales_dataset.xlsx`
- **Period:** August 1 to August 31, 2023
- **Scope:** Leads and paid sales within the period (225 leads, 100 paid sales)
- **Fields include:** salesperson, state, property type, client gender, inspection status, date, sales status

> The dataset contained no records for June or July 2023, so a true month-over-month "decline" comparison was not possible.

## Methodology

1. **Data loading and cleaning (Power Query):** imported the Excel file and added the missing *Sales Status* and *Week of the Month* columns.
2. **Data inconsistencies resolved:**
   - Removed the client phone number column (inaccurate and not relevant to the analysis).
   - Corrected the state column, replacing `PH` with `Port Harcourt`.
3. **Analysis (Excel):** PivotTables to compute conversion rates by each dimension, plus correlation matrices for the secondary analysis.

**Conversion Rate (CR)** = Paid Sales ÷ Total Leads

## Key Findings

**Overall:** 225 leads → 100 paid sales → **44.44% conversion rate**. Conversion efficiency is strong, but total sales volume is low, which suggests the main challenge is **lead volume**, not closing ability.

| Dimension | Segment | Leads | Paid Sales | Conversion Rate |
|---|---|---|---|---|
| Inspection | Attended | 171 | 94 | 54.97% |
| Inspection | Did not attend | 54 | 6 | 11.11% |
| State | Lagos | 132 | 67 | 50.76% |
| State | Port Harcourt | 93 | 33 | 35.48% |
| Property type | Residential | 99 | 64 | 64.65% |
| Property type | Commercial | 104 | 36 | 34.62% |
| Property type | Industrial | 22 | 0 | 0% |
| Gender | Male | 101 | n/a | 72.28% |
| Gender | Female | 124 | n/a | 21.77% |

**Salesperson performance**

| Salesperson | Paid Clients | Total Leads | Conversion Rate |
|---|---|---|---|
| Ngozi | 15 | 21 | 71.4% |
| Funmi | 28 | 49 | 57.1% |
| Chukwudi | 18 | 43 | 41.9% |
| Chioma | 20 | 48 | 41.7% |
| Olumide | 14 | 42 | 33.3% |
| Ahmed | 5 | 22 | 22.7% |

**Highlights**

- **Inspections drive sales:** inspected clients converted at roughly 5x the rate of those who did not.
- **Gender gap:** male clients converted at 72.28% vs 21.77% for female clients.
- **Residential leads the way:** the highest conversion rate and sales volume; Industrial had no conversions.
- **Lagos outperforms Port Harcourt** by about 15 percentage points.
- **Early-month strength:** Week 1 had the highest conversion rate (51.72%).
- **Week 4 anomaly:** a 0% conversion rate across *all* salespersons, which needs investigation (operational issue or data recording gap).

**Correlation analysis (secondary)**

| Relationship with CR | Correlation |
|---|---|
| Inspection attended | +0.88 |
| Male client proportion | +0.89 |
| Female client proportion | -0.89 |
| Residential properties | +0.77 |
| Commercial properties | -0.60 |
| Industrial properties | -0.67 |

## Recommendations

1. **Verify data completeness** for June and July with the Senior Business Analyst and set clear sales volume benchmarks.
2. **Grow lead volume** through new channels (digital marketing, partnerships, referrals) while keeping conversion efficiency high.
3. **Optimize the inspection funnel** with flexible scheduling, pre-inspection materials and virtual inspection options.
4. **Tailor strategies for female clients** through research, adjusted messaging and best-practice workshops.
5. **Replicate Lagos's success** in Port Harcourt and provide targeted support where salespersons struggle.
6. **Focus on Residential**, diagnose Commercial challenges, and review the viability of the Industrial segment.
7. **Close salesperson performance gaps** with coaching and peer learning sessions.
8. **Investigate the Week 4 anomaly** to rule out systemic issues or data recording failures.

## Limitations

- Data covers August 2023 only (no June or July records), so no true decline analysis was possible.
- No data on marketing campaigns, economic conditions, competitors or detailed customer inquiries.
- No price information, so performance by price range could not be analyzed.
- Revenue was assumed to be one unit per paid sale because there is no price or value column.

## Repository Structure

```
├── README.md
├── data/
│   └── sales_dataset.xlsx          # Raw dataset
├── analysis/
│   └── tech_properties_analysis.xlsx   # Cleaned data, PivotTables, correlation tables
├── report/
│   └── tech_properties_report.docx     # Full written report
└── images/
    └── (dashboard / chart screenshots)
```

> Update the file names above to match your actual repository.

## How to Use This Project

1. Clone or download this repository.
2. Open the analysis workbook in Microsoft Excel (2016 or later recommended for Power Query support).
3. Review the **Power Query** steps under *Data > Queries & Connections* to see the cleaning process.
4. Explore the PivotTables and correlation sheets for the full analysis.

## Author

**[Ogbonda, Miracle Chizim]**
[LinkedIn](https://linkedin.com/in/Miracle_Ogbonda) · [Email](mailto:ogbondamiracle71@gmail.com)

---

*This project was completed for analysis and portfolio purposes.*
