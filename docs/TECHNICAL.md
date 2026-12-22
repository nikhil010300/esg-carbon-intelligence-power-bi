# Technical architecture

## Ingestion and transformation

The case study uses activity records, facility and activity classifications, emission factors and source-evidence records. The working design stages raw activity and evidence queries in Power Query, identifies duplicate source record IDs, keeps the audited duplicate groups separately and retains one intended activity record per source ID in the clean fact. Quantities and units are normalized and checked against factors and evidence. The emission calculation is conceptually normalized quantity multiplied by the applicable factor in kg CO₂e per unit, converted to tonnes by dividing by 1,000. Exact M steps and factor provenance require the original source files/model export to inspect independently.

Validation flags cover quantity, unit, emission factor, source evidence and submission timeliness. A status assigns records to Passed, Requires Review or Submission Issue. The report displays a 95% illustrative pass-rate threshold. Multiple flags may affect one activity, so issue totals can exceed the number of non-passing records. Check the actual inclusion/exclusion of flagged records before interpreting emissions as an inventory.

## Semantic model

The core model is a fact constellation with shared dimensions (star-schema-style), not a single fact-only star. Both fact tables have active many-to-one relationships to all four shared dimensions. The one side filters the many side, not the reverse.

| Fact-side key (both facts) | Dimension | One-side key |
|---|---|---|
| activity_date | dim_date | Date |
| facility_id | dim_facility | facility_id |
| activity_type_id | dim_activity_type | activity_type_id |
| factor_id | dim_emission_factor | factor_id |

Eight core relationships plus five automatically generated LocalDateTable relationships appeared in DAX Studio. The latter relate to period/submission/evidence date columns. Audit Issue Types is a disconnected classification table used by a measure; direct cross-filtering to the exception register should not be assumed. Consider disabling Auto date/time only after checking dependencies, and retain the explicit date dimension. Unknown/missing factor keys are data-quality exceptions; relationship configuration does not prove referential integrity.

## Reporting and interactions

- All four pages include a page navigator, consistent headers, cards and charts.
- Pages 1–3 filter by reporting year, facility country and scope; Page 4 by reporting year and facility country.
- Page 2 displays status distribution, issue breakdown, country and monthly pass rates and non-passing records.
- Page 3 current-year logic uses the latest year in selection, prior-year comparison and blank-safe growth; the annual chart is intended to retain both years during year selection. Verify interactions in Desktop.
- Page 4 reporting country refers to the facility country, not customer market. The latter is used as the product-use segmentation dimension.
- Inspect the saved report with all slicers cleared, then test representative country/year/scope combinations and navigation.

## Performance

A DAX Studio query grouped month, country and Scope Label and evaluated three measures. Observed 432 result rows, 13 ms server duration (10 ms FE, 3 ms SE), two SE queries, zero cache hits. This is a one-run local measurement, not an end-to-end report-rendering benchmark or guarantee under larger data volumes.

## Before public release

- Page 4 Product Use KPI field display label in saved metadata is missing its closing parenthesis: use **Product Use (tCO₂e)**.
- The Page 2 display name has trailing whitespace in saved metadata; trim if desired.
- Confirm data sources, local paths, fallback factor methodology and whether review-status emissions are included. Do not publish any confidential data.
- Independently reconcile raw CSV rows, exact factor source/version, factor validity dates, unit conversion and results by key. Check interaction behavior and visual performance in Desktop.
- Add sanitized screenshots of all four pages, a model view and a short demonstration video.
