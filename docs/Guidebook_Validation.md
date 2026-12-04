# India Atlas V1-Quantum FX Reconciliation - Validation

# Table of Contents

- [1. Validation results](#1-validation-results)
  - [1.1 Live model inspection - 2 December 2026](#11-live-model-inspection---2-december-2026)
  - [1.2 Workbook inspection - 2 December 2026](#12-workbook-inspection---2-december-2026)
  - [1.3 File-selection change - 2 December 2026](#13-file-selection-change---2-december-2026)
  - [1.4 Sugar exclusion - 3 December 2026](#14-sugar-exclusion---3-december-2026)
  - [1.5 IS and J3 inclusion - 3 December 2026](#15-is-and-j3-inclusion---3-december-2026)
  - [1.6 Department and risk-center relationships - 3 December 2026](#16-department-and-risk-center-relationships---3-december-2026)
  - [1.7 Sign-adjusted comparison key - 3 December 2026](#17-sign-adjusted-comparison-key---3-december-2026)
  - [1.8 INR development reconciliation - 4 December 2026](#18-inr-development-reconciliation---4-december-2026)
- [2. Outstanding validation](#2-outstanding-validation)

**Working baseline:** [Guidebook index](./India_Atlas_V1_Quantum_FX_Recon_Guidebook.md). Results describe the inspected snapshots, not an approved finance control.

# 1. Validation results

## 1.1 Live model inspection - 2 December 2026

**Environment:** the open `India_Atlas_V1_Quantum_Recon_Semantic` Power BI Desktop model, inspected read-only using `pbi` connection `IndiaRecon-Quantum-55118` at `localhost:55118`. The port and saved connection are session-specific; identify the target again before repeating the checks. The model was not refreshed and no remote SQL was queried. The local [`QuantumFile.tmdl`](../India_Atlas_V1_Quantum_Recon_Semantic.SemanticModel/definition/tables/QuantumFile.tmdl) was also inspected for source context; the relevant filters and key were independently checked in the live partition's `QueryDefinition`.

| Check | Observed result | Interpretation and limitation |
| --- | --- | --- |
| `QuantumFile` rows and deals | 9,046 rows and 4,523 distinct deal numbers; every deal had exactly two rows | This snapshot is at currency-leg grain. Do not equate row count with trade count or add unlike currencies. |
| Dates | Deal dates 17 July 2025-1 December 2026; maturity dates 31 December 2025-29 October 2027 | These are loaded-data ranges, not evidence of the source file's report date or complete population. |
| Retained mappings | No blank derived risk centers; all 9,046 `Atlas_Altcode` values blank | Blank risk centers were filtered out before loading, so the raw missing count is unknown. |
| Compound key | 9,032 distinct keys; 14 duplicate key groups covering 28 rows, each group containing two distinct deal numbers | The existing risk-center, maturity, amount and rate key is not unique. It omits deal and currency identifiers and is not an approved matching rule. |
| Seven candidate risk centers | 1,954 rows and 977 deals, including unresolved Dept 122 mapping | This is an illustrative filter using the [business mapping baseline](./Guidebook_Data_Mapping.md), not an approved in-scope population. |
| Illustrative maturity window | 282 rows have maturity on or after 1 December 2026; 96 of those rows belong to the seven candidate centers | This is a fixed example date, not an agreed operational cutoff or a substitute for an open-status rule. |
| Source scope | Live M filters entity to `IN02-FINPF-HEDGE` and removes rows with an empty derived profit/risk center | All row counts are after those transformations; excluded records and source completeness were not measured. |
| Source selection | M requests a maximum of ten matching SharePoint items without server-side ordering, then sorts the returned subset by filename | The latest file is not guaranteed when more than ten items match. The selected filename and source cutoff were not verified. |
| Partition metadata | `QuantumFile` refreshed `2/12/2026 6:14:10 AM`; `allfut` refreshed `27/10/2026 2:36:53 AM` | CLI metadata timestamps are recorded as displayed; timezone was not established. The different refresh dates prevent a same-cutoff comparison. |
| Calculated `FinalKey` | Partition reported `SemanticError`: `Cannot find table 'Atlas V1'.` | Do not rely on this calculated table as a working reconciliation. |

**Reproduction:** after explicitly selecting the target connection, `pbi --json -c <connection> table get QuantumFile`, `column list --table QuantumFile`, and `partition list --table QuantumFile` inspect metadata. Execute these DAX queries with `pbi --json -c <connection> dax execute -` through standard input:

```dax
EVALUATE
ROW(
    "rows", COUNTROWS(QuantumFile),
    "deals", DISTINCTCOUNT(QuantumFile[Deal No]),
    "minDealDate", MIN(QuantumFile[Deal_Date]),
    "maxDealDate", MAX(QuantumFile[Deal_Date]),
    "minMaturity", MIN(QuantumFile[MATURITY_Date]),
    "maxMaturity", MAX(QuantumFile[MATURITY_Date]),
    "blankRiskRows", COUNTROWS(FILTER(QuantumFile, ISBLANK(QuantumFile[Profit Risk Center]))),
    "blankAltRows", COUNTROWS(FILTER(QuantumFile, ISBLANK(QuantumFile[Atlas_Altcode]))),
    "notTwoLegDealCount", COUNTROWS(FILTER(VALUES(QuantumFile[Deal No]), CALCULATE(COUNTROWS(QuantumFile)) <> 2))
)
```

```dax
EVALUATE
ROW(
    "keyDistinct", DISTINCTCOUNT(QuantumFile[Compound key]),
    "duplicateKeyGroups", COUNTROWS(FILTER(VALUES(QuantumFile[Compound key]), CALCULATE(COUNTROWS(QuantumFile)) > 1)),
    "duplicateKeyRows", SUMX(FILTER(VALUES(QuantumFile[Compound key]), CALCULATE(COUNTROWS(QuantumFile)) > 1), CALCULATE(COUNTROWS(QuantumFile)))
)
```

```dax
EVALUATE
SELECTCOLUMNS(
    FILTER(INFO.PARTITIONS(), [Name] IN {"allfut", "QuantumFile", "FinalKey"}),
    "Name", [Name], "State", [State], "Refreshed", [RefreshedTime], "Error", [ErrorMessage]
)
```

The CLI returns blank for a zero-row `COUNTROWS` result. Querying the live `INFO.PARTITIONS()` `QueryDefinition` for `QuantumFile` established the filter and source-selection observations. Refer to the mapping baseline for the seven candidate risk centers; no date or population filter above is approved for production.

## 1.2 Workbook inspection - 2 December 2026

**Method:** read the supplied Excel workbooks with `openpyxl`, inspecting worksheet headers, cached values and representative formulas without recalculating the workbooks.

- The [internal FX workbook](../Internal%20FX%20File%2016%20OCT.%202026.xlsx), `Internal FX MYR USD` row 82, records booking `10020413`, cancellation reference `10163677`, risk center `3170002300`, trade date 12 March 2026 and maturity 15 April 2026.
- The [September P&L workbook](../PF%20wise%20-YTD%20PNL%20Data%20-%20SEP%2726.xlsx), `One PNL Report` rows 136-137, contains MYR and USD legs for booking `10020413` with the same trade date, maturity and contract rate. The amounts have opposite signs to the corresponding internal-workbook values. This is a candidate booking link, not proof of an approved sign convention, an Atlas match, or source equivalence. Risk center `3170002300` is corporate and not a confirmed in-scope India platform.
- The same P&L sheet contains deal `10163677`, but its observed legs have the same directions as the example booking and mature in May rather than April. Do not assume the internal cancellation-reference label alone proves an offset; obtain a business-validated example.
- In `One PNL Report`, representative formulas include `BH3 = IF(AB3>$A$1,"Open","Close")` and `BD3 = IF(F3="Future contract",(M3+AY3),(M3+AY3-O3))`. `Commercial PF View` uses negative `SUMIF` references to `Finance PF View`; the latter includes difference formulas such as `H7 = G7-D7`. These demonstrate workbook calculations, not an approved Atlas reconciliation method. Formula presence and cached values were not verified for every row or recalculated.
- The P&L worksheet reports 30 September 2026 in `A1`; the internal workbook is dated 16 October 2026. A common cutoff, source population and lifecycle basis must be established before comparing totals or interpreting omissions as exceptions.

## 1.3 File-selection change - 2 December 2026

The saved local [`QuantumFile.tmdl`](../India_Atlas_V1_Quantum_Recon_Semantic.SemanticModel/definition/tables/QuantumFile.tmdl) now requests `$orderby=FileLeafRef desc` and `$top=1` from SharePoint before selecting the result. The no-file error remains explicit. The filename ordering assumes consistent, date-sortable names; a creation timestamp is not used. User-provided model version `0.1.0` is recorded in the [README](../README.md) and the non-loaded `developer_note` expression.

**Validation:** static checks confirmed the request options, unchanged downstream query, explicit empty-result guard and consistent dependency metadata; a 20-name synthetic fixture confirmed the intended date-sortable naming assumption, not SharePoint behavior. After reopening the project, `pbi` connection `IndiaRecon-Quantum-62947` showed the changed M definition and `developer_note`, with no `developer_note` model table. With user approval, `pbi --json -c IndiaRecon-Quantum-62947 partition refresh QuantumFile --table QuantumFile` succeeded. `INFO.PARTITIONS()` then reported state `1`, no error, and refreshed time `2/12/2026 6:58:26 AM` as displayed by the CLI; timezone was not established. A DAX count returned 9,046 rows and 4,523 distinct deals.

**Limitations:** section 1.1 describes the earlier live inspection, before the change. The refreshed table does not expose the selected filename, and the actual number of matching SharePoint items was not established. Verify the selected filename against the complete matching library population, including a case with more than ten matches, before closing the delivery gate. The no-file error branch was checked statically, not exercised against SharePoint.

## 1.4 Sugar exclusion - 3 December 2026

**Environment and method:** reopened `India_Atlas_V1_Quantum_Recon_Semantic` Desktop model, named CLI connection `IndiaRecon-Scope-51466` at `localhost:51466`. Following explicit user approval of full-model CLI import, exported a backup, removed only the sugar counterparty clause in a working export, and applied it with `pbi database import-tmdl`. Updated the same clause in the saved project definition. The backup and verification exports are retained in the session workspace; the connection is session-specific.

**Confirmed checks:** before import, an assert-based comparison established that only the `QuantumFile` partition definition changed, by exactly removing `or [Counterparty] = "IN02-SUGAR"`. CLI model diff reported one changed table and partition, with no column, measure, relationship or model-property changes. After import, Atlas retained 41,699 loaded rows and Quantum retained 2,042 rows, including 64 sugar rows, because no source refresh was requested. Both import partitions remained ready with unchanged refresh timestamps. The existing `FinalKey` error, `Cannot find table 'Atlas V1'.`, remained unchanged.

**Limits and next action:** the new query excludes sugar on the next refresh; it does not remove already-loaded sugar rows immediately. Refresh and verify zero retained sugar rows before using the report as a sugar-excluded result. No SQL or SharePoint source refresh was run. Model version `0.1.0` and dependency metadata are unchanged; this scope edit is not evidence of a newly tested release or production acceptance.

## 1.5 IS and J3 inclusion - 3 December 2026

**Decision and source evidence:** the user approved adding IS and J3, restoring sugar, and adding the user-supplied J3 counterparty `IN02-FFS`. This supersedes section 1.4's sugar-excluded scope. Separately approved read-only queries against Atlas V1 PROD `CSM1PATGSQL001\ATG11_DBPRD`, database `itas`, returned 47 rows from `ITASApplication.is_allfut` and 76 from `ITASApplication.j3_allfut` with `fut02_trdat >= 20260101 AND fut02_trdat < 20270101`. These are all-instrument row counts, not distinct-trade counts or a maturity-date population.

**Implementation:** explicitly selected the reopened Desktop model using CLI connection `IndiaRecon-IS-J3-61990` at `localhost:61990`. Exported `is-j3-before` as a backup, edited a working export, and applied it with `pbi database import-tmdl` following user approval. The `allfut` company allowlist adds only `is` and `j3`; the Quantum allowlist adds only `IN02-SUGAR` and `IN02-FFS`. Saved project definitions receive the same changes. Existing lookup definitions already include IS and J3 and are unchanged.

**Confirmed validation:** an assert-based comparison and CLI model diff established exactly two changed partition definitions (`allfut`, `QuantumFile`), with no changes to columns, measures, relationships or other model properties. Before and after import, loaded counts remained Atlas 41,707 and Quantum 1,978. Both partitions remained ready, with refresh times unchanged at `3/12/2026 8:45:39 AM` and `3/12/2026 8:45:03 AM` as displayed; timezone was not established. The existing `FinalKey` error (`Cannot find table 'Atlas V1'.`) remains.

**Limits and next action:** no refresh was run. Newly included source populations are not yet loaded; their row counts, field mappings and source access must be checked after an approved refresh. The current department lookup has no J3 rows, so J3 risk-center completeness is unresolved. The existing department-only deduplication can discard company-specific lookup rows and was not changed in this scope edit. No trade-level mapping or production control is validated by these filter changes. Model version `0.1.0` and dependency metadata are unchanged; no new tested release is claimed.

## 1.6 Department and risk-center relationships - 3 December 2026

**Environment:** open `India_Atlas_V1_Quantum_Recon_Semantic` Desktop project, explicitly connected via `pbi` at `localhost:53301`. The user had updated the J3 category transformations and removed department-only deduplication before this change. The live model was backed up, modified using CLI, recalculated without an external source refresh, and saved to the PBIP in Desktop.

**Checks:** 127 loaded department rows had 127 distinct nonblank normalized company-department keys; nine rows were J3. `allfut` retained 44,783 rows and `QuantumFile` 1,978. The calculated dimension contained 21 nonblank risk centers. DAX compared relationship-filtered counts with direct key filters for all 127 department keys and all 21 centers plus the relationship's unknown blank member: zero mismatches. Filtering the department table to J3 returned 225 Atlas rows and left all 1,978 Quantum rows visible, as intended for single-direction filtering. Before the change, 554 Atlas rows had no company-department lookup match: 342 I6 and 212 IG; none of the 225 J3 rows lacked a risk center.

**Scope and limits:** the CLI diff against the pre-change export showed only two calculated columns, one calculated table and three relationships. The previously existing `FinalKey` partition error (`Cannot find table 'Atlas V1'.`) remains. Loaded data, mappings and keys were not checked against remote sources, source freshness or business approval; future duplicate company-department keys can prevent the one-side relationship from processing. Quantum still excludes rows lacking a derived risk center before load. This is not a validated trade-matching rule or production control.

**Reproduction:** with the intended Desktop model explicitly selected, run `pbi --json -c <connection> relationship list` and execute the following DAX. `COUNTROWS` returns blank when the filtered table is empty.

```dax
EVALUATE ROW(
    "Department rows", COUNTROWS(cmy102_dept),
    "Distinct keys", DISTINCTCOUNT(cmy102_dept[CompanyDeptKey]),
    "Blank keys", COUNTROWS(FILTER(cmy102_dept, ISBLANK(cmy102_dept[CompanyDeptKey]))),
    "Atlas rows", COUNTROWS(allfut),
    "Quantum rows", COUNTROWS(QuantumFile),
    "J3 Atlas rows", CALCULATE(COUNTROWS(allfut), cmy102_dept[Company] = "j3"),
    "J3 filter Quantum rows", CALCULATE(COUNTROWS(QuantumFile), cmy102_dept[Company] = "j3")
)
```

## 1.7 Sign-adjusted comparison key - 3 December 2026

**Environment and method:** selected the open `India_Atlas_V1_Quantum_Recon_Semantic` model at `localhost:53301` using `pbi`; backed up the model, added the calculated key described in the [mapping](./Guidebook_Data_Mapping.md#3-current-model-fields), and ran a Calculate-only refresh of `allfut`. No SQL or SharePoint source refresh was run. The existing Power Query key and source definitions remain unchanged.

**Checks:** the loaded model retained 44,783 Atlas rows and 2,208 Quantum rows. Across all loaded Atlas rows, every nonblank buy comparison key equalled its original key and every nonblank sell key equalled the key rebuilt with negated `ConValue`. The 554 blank comparison keys corresponded to blank risk centers; no unsupported directions were observed. On expiry/maturity dates from September to December 2026, comparison with the existing Quantum key returned 22, 52, 30 and 7 one-to-one candidate keys respectively, covering 111 Atlas rows and 111 Quantum legs from 111 deals. Six candidate pairs had different trade dates and remain review items. The `FinalKey` partition remained in its pre-existing error state.

**Limits:** the 111 candidates are not confirmed trades; Quantum has currency-leg rows and the second leg is not established by this match. The historical source cutoff, source completeness, sign interpretation and finance acceptance remain unverified. The new key is not connected to a report visual or match table. Blank keys and duplicate or ambiguous keys require explicit review, not classification as ordinary unmatched trades. Version `0.1.0` and dependency metadata are unchanged; no newly tested release is claimed.

## 1.8 INR development reconciliation - 4 December 2026

**Environment:** the open `India_Atlas_V1_Quantum_Recon_Semantic` model at `localhost:64691`, inspected and modified with `pbi` connection `IndiaRecon-Investigation-64691`. Only calculation refreshes were run; SQL and SharePoint were not refreshed. `allfut` and `QuantumFile` partition timestamps were 4 December 2026 00:35:37 and 00:34:39 respectively, as displayed; timezone, actual source cutoff and selected Quantum filename remain unverified. The pre-change live model export is retained under `ignore\inr-recon-before-20261204`.

**Checks:** with the shared month dimension filtered to September-December 2026, the loaded snapshot returned 111 direct candidates, 254 Atlas rows without a direct Quantum candidate, 103 Quantum INR legs without a direct Atlas candidate, and no ambiguous or missing-input rows in that window. Four separate converted candidates overlap the no-direct outcomes; one has different trade dates. Across all months, 28,102 eligible Atlas rows and 979 eligible Quantum INR legs were represented in the direct result, counting each direct pair once on each side. Missing-input keys and direct candidates with blank required amounts or deal IDs were checked; no invalid rows were found. No blank-month rows occurred in this snapshot.

The saved conversion expression counts **all** loaded USD/INR INR and USD source legs for deal uniqueness, including incomplete legs, and requires nonblank equal trade dates between legs. Executing that expression against the live snapshot produced the same four candidate keys as the initial live table. Synthetic incomplete-duplicate-leg and missing-trade-date fixtures retained only eligible deals. The saved PBIP contains this stricter expression; the already-open live prototype retains the earlier expression until the PBIP is reopened. The live direct result and month relationships were calculated and tested, and the report passed `pbi report validate --full`; the saved page has not been opened or visually tested in Desktop.

**Limits:** these are candidate comparisons, not confirmed matches, missing trades, actual settlement status, or a finance-approved control. Quantum source rows filtered out upstream cannot appear as missing-mapping exceptions. Trade dates are review flags; Atlas `Sett Date` is displayed separately and its closure semantics are unresolved. Clear the page filter to examine other or blank months. The existing `FinalKey` error (`Cannot find table 'Atlas V1'.`) remains. The development result does not establish a common source cutoff, source completeness, approved matching rules, tolerance, or financial impact.

**Detail layout update, 4 December 2026:** using `pbi` against the open Desktop model at `localhost:57014`, created and calculated `INR Candidate View`, connected it to the existing month dimension, and exported its definition to the PBIP. No SQL or SharePoint source refresh was run. The report's combined candidate table, match-type slicer and two source exception tables are defined in the local PBIR; the earlier converted-details visual is hidden. Report validation with `pbi report validate --full` returned no errors or warnings. The CLI sent the approved reload shortcut, but Desktop was minimized and the rendered result could not be visually verified.

**Checks:** a DAX query applying September 2026 through the month dimension returned 22 direct and 3 converted candidates, 154 Atlas no-direct-candidate rows and 26 Quantum no-direct-candidate rows. Across all loaded months, the view contained 672 direct and 4 converted candidates, 27,430 Atlas exceptions and 307 Quantum exceptions; four conversion candidates were flagged in each exception side as well as in the combined table. No ambiguous or missing-input exception lacked an explanation. The ambiguous-key explanation reported source-side key counts, including keys with duplicate rows on only one side. These counts describe the loaded snapshot and overlap by design; they are not confirmed financial matches or missing trades.

# 2. Outstanding validation

- Confirm the governed Quantum artifact and its equivalence, if any, to the internal workbook.
- Obtain an approved SQL scope and current Atlas extract; agree a common source cutoff before comparison.
- Obtain a business-checked Atlas/Quantum trade and a cancellation example, including expected results.
- Validate raw-source exclusions, duplicate keys, currency-leg signs and units, lifecycle status, mappings, and approved tolerances.
- Test file selection beyond ten matches and confirm the actual selected source filename and report date.

See the [delivery guidebook](./Guidebook_Delivery.md) for action ownership and acceptance gates.
