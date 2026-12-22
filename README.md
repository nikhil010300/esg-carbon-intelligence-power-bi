# ESG & Carbon Intelligence Dashboard

An end-to-end Power BI portfolio case study for a simulated multi-country manufacturing organization. The report combines greenhouse gas (GHG) emissions analysis, operational data quality, audit exceptions and Scope 3 value-chain analytics.

**Author:** Nikhil Singh  
**Reporting period:** January 2023 – December 2024  
**Tools:** Power BI Desktop, Power Query, DAX, DAX Studio  
**Data:** Synthetic activity records and illustrative factors; not an actual corporate GHG inventory or an independently assured ESG disclosure.

## Business questions

- How much carbon is associated with Scope 1, 2 and 3 activities?
- Which facilities, business units, activities and countries contribute most?
- How have emissions changed year over year?
- Which data quality issues require remediation?
- Where should supplier and product-use emissions investigations focus?

## Key findings (all reporting years and countries)

| Metric | Result |
|---|---:|
| Total carbon emissions | 48,832.88 tCO₂e |
| Scope 1 | 1,222.29 tCO₂e |
| Scope 2 | 6,627.52 tCO₂e |
| Scope 3 | 40,983.07 tCO₂e |
| Scope 3 contribution | 83.93% |
| 2023 emissions | 24,727.87 tCO₂e |
| 2024 emissions | 24,105.01 tCO₂e |
| YoY change | −622.86 tCO₂e (−2.52%) |
| Clean activity rows | 9,624 |
| Data quality pass rate | 97.11% |
| Records requiring review | 250 |
| Submission issues | 28 |
| Excess duplicate rows | 48 |
| Product use emissions | 38,074.90 tCO₂e |
| Purchased materials emissions | 1,395.31 tCO₂e |

Product use represents 92.90% of Scope 3 emissions, indicating a priority area for further investigation. Source evidence issues are the largest displayed validation issue type. Issue categories may overlap and should not be interpreted as counts of unique affected records.

## Interactive Dashboard Demonstration

A 76-second walkthrough showcasing interactive filtering,
carbon emissions analysis, data quality auditing and
Scope 3 supplier intelligence.

https://github.com/user-attachments/assets/e3001f16-0e82-4f5f-a58b-06b5a97a3498



## Dashboard Preview

### 1. Executive Overview
![Executive Overview](Screenshots/01-executive-overview.png)

### 2. Data Quality & Audit Intelligence
![Data Quality](Screenshots/02-data-quality-audit.png)

### 3. Carbon Emissions Analysis
![Carbon Emissions](Screenshots/03-carbon-emissions-analysis.png)

### 4. Supplier & Scope 3 Intelligence
![Scope 3 Intelligence](Screenshots/04-supplier-scope3.png)

## Semantic Model
![Data Model](Screenshots/05-data-model.png)

## Performance Validation
![DAX Studio Performance](Screenshots/06-performance-validation.png)

The tested analytical query returned 432 rows
with a server execution time of 13 ms.


## Architecture

```mermaid
flowchart LR
  A[Activity and reference inputs] --> B[Power Query staging and validation]
  B --> C[fact_activity_clean]
  B --> D[audit_duplicate_records]
  E[dim_date] --> C & D
  F[dim_facility] --> C & D
  G[dim_activity_type] --> C & D
  H[dim_emission_factor] --> C & D
  C --> I[DAX measures]
  D --> I
  J[Audit Issue Types] -. measure logic .-> I
  I --> K[Four report pages]
  I --> L[DAX Studio tests]
```

## How to explore

1. Download [the PBIX](report/ESG_Carbon_Intelligence.pbix) and open it in Power BI Desktop.
2. Navigate through the four pages, change slicers and inspect the exception register.
3. For technical validation, connect DAX Studio to the open model and execute the individual queries in [validation](validation/).
4. Imported model data can be explored without refreshing. Source CSVs and their path configuration are not included in this package; refresh and independent source reconciliation require the original inputs.

## Documentation

- [Technical architecture and methodology](docs/TECHNICAL.md)
- [Data dictionary and KPI definitions](docs/DATA_DICTIONARY.md)
- [Test results and limitations](docs/VALIDATION.md)

## Evidence and limitations

Report page and visual references were inspected from the saved PBIX package. Numerical results, model relationship configuration and a 13 ms server-duration observation were recorded from DAX Studio screenshots. The result is an internal model consistency check, not an assurance opinion or an independent validation of all source factors. Execution times are workload- and machine-specific. The 95% quality benchmark is illustrative. Emissions trends do not establish the cause of a reduction or the feasibility of interventions.

Dashboard screenshots and a recorded walkthrough can be added to the repository after confirming they contain no sensitive material.
