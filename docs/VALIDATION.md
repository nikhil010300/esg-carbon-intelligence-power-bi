# Internal technical validation

**Evidence date:** 22 December 2026 (local time).  
**Evidence:** user-provided DAX Studio result screenshots and saved performance query; final report package inspected locally. No live Power BI engine was available to independently re-execute the tests in this workspace.

| Test | Observed result | Assessment |
|---|---|---|
| 01 Scope reconciliation | Total 48,832.880416617; Scope 1 1,222.291796042; Scope 2 6,627.51951128; Scope 3 40,983.069109295; rounded difference 0 | Reconciles to 2 decimals |
| 02 Quality statuses | Passed 9,346; Requires Review 250; Submission Issue 28; total 9,624; passed 97.11% | Reconciles |
| 03 Duplicates | 96 audit rows; 48 distinct source IDs; 48 excess rows; dashboard measure 48 | Audit populations reconcile |
| 04 YoY | 2023 24,727.87; 2024 24,105.01; difference −622.86 (−2.52%); 2023 previous and YoY blank | Matches expected behavior |
| 05 Scope 3 | 40,983.07 total; 83.93% share; materials 1,395.31; product use 38,074.90; residual 1,512.86; product use share 92.90% | Matches report measures |
| 06 Relationships | 8 core + 5 auto-date; 13 active, many-to-one, single direction | Intended relationship configuration observed |
| 07 Performance | 432 rows, 13 ms total, 10 ms FE, 3 ms SE, 2 SE queries, 0 cache hits | One local query successfully profiled |

## Duplicate investigation

The first test incorrectly assumed every audit row was an excess duplicate and reconstructed 9,720 original records. The revised query showed 96 audit rows representing 48 unique source IDs and 48 excess duplicates, matching the dashboard. Clean + excess = 9,672 reconstructed raw records (not independently counted from the raw staging query). Duplicate rate on this reconstructed denominator is approximately 0.50%. Verify unique clean IDs and raw input totals separately before making an assurance claim.

## Reproduction

Connect DAX Studio to the open PBIX. Run each .dax file on its own. For test 07 enable Server Timings, and record cold and warm cache timings separately if benchmarking. The provided performance query is the exact uploaded query. Tests 01–06 were reconstructed from the queries used in the conversation; these packaged scripts were not rerun here.

## Limitations

The tests check internal consistency of measures and configuration, not independent accuracy of each underlying activity, factor or inventory boundary. No refresh, full visual interaction audit, source CSV inspection, referential-integrity test, row-level security test or scale benchmark was performed here. The 95% target is illustrative. This report is a simulated case study, not an official disclosure.
