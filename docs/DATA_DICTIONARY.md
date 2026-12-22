# Data dictionary and KPI definitions

This is a practical dictionary of the key tables/fields based on saved visual references, DAX Studio screenshots and the project development notes, not an exhaustive machine-extracted schema. Types are intended logical types; exact model types, hidden columns, and calculated expressions should be confirmed in Desktop.

| Table | Grain / purpose | Key and other important fields |
|---|---|---|
| fact_activity_clean | One intended retained activity row per source record | source_record_id, activity_date, facility_id, activity_type_id, factor_id, supplier_id, product_id, customer_market, Customer Market Name |
| audit_duplicate_records | All rows in flagged duplicate groups (96 rows, 48 distinct source IDs) | source_record_id, activity_date, facility_id, activity_type_id, factor_id |
| dim_date | Calendar day | Date, year, year_month |
| dim_facility | Facility reference | facility_id, facility_name, country, business_unit |
| dim_activity_type | Activity classification | activity_type_id, activity_type, Scope Label, ghg_category |
| dim_emission_factor | Factor reference | factor_id; factor value, unit, source and validity metadata as described in the source design |
| Audit Issue Types | Disconnected issue classification | Issue Type |

## Activity fields

| Field | Meaning |
|---|---|
| source_record_id | Source activity identifier / duplicate grouping key |
| activity_date | Reporting activity date used with dim_date |
| facility_id | Reporting facility reference |
| activity_type_id | Activity classification reference |
| factor_id | Emission factor reference |
| supplier_id | Supplier identifier for relevant activities |
| product_id | Product identifier where applicable |
| customer_market | Customer market code |
| Customer Market Name | Readable customer market name derived from the code |
| data_quality_status | Passed / Requires Review / Submission Issue |
| quantity_status | Quantity validation |
| unit_status | Unit validation |
| factor_status | Emission factor validation |
| evidence_status | Source evidence validation |
| timeliness_status | Submission timeliness |
| normalized_quantity | Quantity expressed in the expected unit (design notes) |
| emissions_tco2e | Calculated tonnes CO₂e (design notes) |

## DAX measures

These are semantic definitions, not an extracted verbatim measure export.

| Measure | Business definition |
|---|---|
| Total Carbon Emissions | Aggregate modeled activity emissions in tCO₂e |
| Scope 1 / 2 / 3 Emissions | Emissions by their respective GHG scope classification |
| Total Activity Records | Retained activity row count |
| Passed Records | Count of retained rows with Passed quality status |
| Data Quality Pass Rate | Passed records divided by total activity records |
| Records Requiring Review | Count with Requires Review status; excludes separate Submission Issue status |
| Duplicate Records Removed | Excess rows above one row per distinct source ID in the duplicate audit population |
| Audit Issue Count | Count for the selected issue classification; overlapping issue groups are possible |
| Current Year Emissions | Emissions for the latest year in the selected date context |
| Previous Year Emissions | Emissions for that year minus one |
| YoY Emissions Change | Current minus previous; blank if prior-year data are absent |
| YoY Emissions Change % | Change divided by previous year (blank-safe) |
| Scope 3 Contribution % | Scope 3 divided by total carbon emissions |
| Purchased Materials Emissions | Scope 3 emissions from purchased steel/plastic activities in this simulated model |
| Product Use Emissions | Scope 3 use-of-sold-equipment lifetime electricity emissions |

Do not infer official GHG Protocol compliance from measure labels alone. Exact expressions and source factor assumptions should be exported from the live model if needed.
