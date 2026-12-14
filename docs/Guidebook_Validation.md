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
  - [1.9 Aggregate match review - 4 December 2026](#19-aggregate-match-review---4-december-2026)
  - [1.10 Workbook-based trade and P&L tests - 8 December 2026](#110-workbook-based-trade-and-pl-tests---8-december-2026)
  - [1.11 INR reconciliation v0.2.0 - 8 December 2026](#111-inr-reconciliation-v020---8-december-2026)
  - [1.12 Historical CTS and ticket check - 9 December 2026](#112-historical-cts-and-ticket-check---9-december-2026)
  - [1.13 Dept 122 loaded-model mapping - 10 December 2026](#113-dept-122-loaded-model-mapping---10-december-2026)
  - [1.14 Quantum lot fields - 10 December 2026](#114-quantum-lot-fields---10-december-2026)
  - [1.15 Multi-currency development v0.3.0 - 10 December 2026](#115-multi-currency-development-v030---10-december-2026)
  - [1.16 Hidden page and table cleanup - 10 December 2026](#116-hidden-page-and-table-cleanup---10-december-2026)
  - [1.17 Independent FX scenarios - 10 December 2026](#117-independent-fx-scenarios---10-december-2026)
  - [1.18 Controller comparison pages - 10 December 2026](#118-controller-comparison-pages---10-december-2026)
  - [1.19 Matched-page matrix revision - 10 December 2026](#119-matched-page-matrix-revision---10-december-2026)
  - [1.20 USD notional comparison - 14 December 2026](#120-usd-notional-comparison---14-december-2026)
  - [1.21 USD P&L page - 14 December 2026](#121-usd-pl-page---14-december-2026)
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

## 1.9 Aggregate match review - 4 December 2026

**Environment:** the open `India_Atlas_V1_Quantum_Recon_Semantic` Desktop model, inspected with `pbi` connection `IndiaRecon-20261204-reopened`. No Atlas SQL or Quantum SharePoint source refresh was run. The new calculated table alone was processed with `RefreshType.Calculate`.

**Change:** added `INR Aggregate Reconciliation` and its one-to-many relationship to `INR Recon Month[Date]`. Added the visible `DEV - Aggregate match review` PBIR page with a month slicer, three bucket-count cards, and a residual-bucket detail table. The page filter initially selects September-December 2026, matching the existing direct-reconciliation page. The exported table and relationship definitions were copied into the PBIP; no existing source partitions were changed.

**Observed results:** the calculated table contained 22,613 aggregate buckets over the loaded snapshot: 2 equal-total candidate buckets, 223 shared buckets with amount differences, and 22,388 one-sided buckets. The two equal-total buckets are both in April 2026 and cover four residual rows on each system in total; this is not four confirmed trade matches. In the page's September-December 2026 default window, 264 buckets were present: zero equal-total candidates, 55 amount-difference buckets, and 209 one-sided buckets. These results use five-significant-figure rate buckets, separate signed sides, and equality of summed signed INR after rounding to 0.001; none of those rules is business-approved.

**Visual binding correction, 4 December 2026:** the aggregate detail table and month slicer had their model columns serialized as `Measure` fields. Updated those projections to `Column`; the three summary cards remain bound to measures. A schema assertion confirmed all 10 detail fields, the slicer field, and all three card measures exist in the connected model. `pbi report validate` returned valid with no errors across 26 files.

**Outcome sections, 4 December 2026:** added four measures for Atlas/Quantum source-row counts and signed INR totals within equal-total buckets. Replaced the combined detail table with a matched-candidate matrix and separate Atlas and Quantum unmatched tables. The matrix filters to `Equal total (candidate)`; the Atlas table includes `Atlas-only bucket` and `Amount difference`, and the Quantum table includes `Quantum-only bucket` and `Amount difference`. Thus unequal-total buckets intentionally appear in both unmatched tables. Table projections were corrected to `Column` fields; assertions confirmed all 10 projections in each table, and the filters contain exactly the approved outcomes. At that stage, the page retained its September-December 2026 filter, month slicer, and three summary cards; the later trade-detail correction below removes the fixed page filter.

**Observed results:** live DAX returned 2 equal-total buckets across all months, with 4 source rows on each system and signed INR totals of `-279,740,000` on both sides. Outcome counts were 22,314 Atlas-only, 76 Quantum-only, 223 unequal-total, and 2 equal-total buckets: 22,615 in total. The Atlas unmatched table therefore contains 22,537 buckets (Atlas-only plus unequal-total), and the Quantum unmatched table contains 299 (Quantum-only plus the same 223 unequal-total buckets). The current one-sided measure also returned 22,390. This differs by two from the earlier recorded 22,613 total and 22,388 one-sided count; no source refresh was run, and the discrepancy is unexplained. In the retained September-December page-filter window, DAX returned no equal-total buckets, so the matched-candidate matrix is expected to be empty.

**Validation:** `pbi report validate --full` returned valid with no errors or warnings. The saved aggregate table definition contains the four new measures. Desktop was not reloaded or visually checked; counts and measure results were read from the open live model, which differs from the saved PBIP across 12 pre-existing table definitions. Only the aggregate table's measure definitions were copied to the PBIP; existing source partitions were not changed.

**Trade-detail matrix correction, 4 December 2026:** the matched view was empty under its original September-December page filter because the checked snapshot had no equal-total candidate buckets in that range; both candidates were in April 2026. Removed the fixed page filter so the page opens to all months. Added the calculated `INR Aggregate Trade Details` table with one row per contributing source row for equal-total candidate buckets, using the same residual eligibility and bucket dimensions. Its row hierarchy is month, risk center, rate bucket, signed side, source system, and source trade ID. Atlas IDs display Serial and Unique; Quantum IDs display Deal No. Amounts and rates remain attached to their own system rows; no cross-system trade pairing is inferred. The amount measure is blank at bucket-only rows, and the rate measure is shown at trade-ID rows. Added a one-to-many relationship to `INR Recon Month`, so the month slicer filters the detail matrix.

**Checks:** the calculated detail table returned 8 rows for the two equal-total April buckets: four Atlas and four Quantum records. DAX returned the expected source amount and rate for each ID. Filtering the shared month dimension to April returned 8 detail rows; September returned none. The new table was processed with `RefreshType.Calculate` only; no SQL or SharePoint source refresh was run. The matrix's six row fields and two measure bindings were confirmed, and `pbi report validate --full` returned valid with no errors or warnings. The new table and month relationship were saved in the PBIP; no existing source partitions were changed.

**Limits:** source IDs identify individual records within their own systems only; the display does not assert a one-to-one pairing between Atlas and Quantum. The page now defaults to all months, so its unmatched tables also include all available bucket exceptions. The saved PBIP still differs from the open model across 12 pre-existing tables; the aggregate and detail table additions leave those definitions untouched. Desktop was not reloaded or visually checked because doing so could replace the open model's divergent in-memory state. Aggregate buckets remain a review fallback, not an approved many-to-many match, and must not be added to 1:1 counts as confirmed trades.

## 1.10 Workbook-based trade and P&L tests - 8 December 2026

**Environment:** Atlas `allfut` rows exported read-only with `pbi dax execute` from the open model, connection `IndiaRecon-20261208-64831` at `localhost:64831`; no refresh was run and the model was not changed. Quantum rows came from the [YTD P&L workbook](../PF%20wise%20-YTD%20PNL%20Data%20-%20SEP%2726.xlsx), `One PNL Report` (7,344 legs, 3,672 deals). The [internal FX workbook](../Internal%20FX%20File%2016%20OCT.%202026.xlsx), `Internal ` sheet rows 4-3312, was used only as a cross-check. Analysis was done in Python; temporary exports were deleted afterwards.

**Population:** Profit/Risk Centers for GRAINS, OILS, RICE, SUGAR and FFS; USD/INR; CTS excluded; maturities January-September 2026 plus positions open at 30 September with trade date on or before 30 September. Month-end close-outs were excluded from trade matching (Atlas memo cancel/rollover/closed; Quantum `SGP…` tickets). Tests used the exact-maturity rule in force at the time, before the [8 December same-month decision](./Guidebook_Business.md#2-scope-and-users).

**Register benchmark:** of 465 Atlas trades bridged to Quantum through the register, the earlier model pairing chose the same Quantum deal for 410 and a different deal for 49. In all 49, the register's booking number pointed to a deal whose amount and rate did not match the register row, so the model's pairing was correct and the register was mis-keyed. 104 Quantum deals aggregate several register rows, 35 of them at mixed rates.

**Trade-level results:** `SWPINTPL` sweeps (1,198 Atlas rows) produced only 6 matches and were set aside. Atlas `NSEFX` (729 rows) against Quantum (718 legs):

| Outcome | Rows |
| --- | ---: |
| Exact on risk center, trade date, maturity, rate (4 dp) and signed INR | 446 |
| Same, INR differs by ₹0.01-₹0.96 | 3 |
| Summed same-rate group | 2 per side |
| Maturity one day apart, all March 2026 (Atlas 31 March, Quantum and register 30 March) | 54 |
| Trade date differs only | 17 |
| Same key, INR differs by ₹8-₹79 (Atlas whole-USD notional vs round INR in Quantum; FFS and SUGAR) | 25 |
| Same key, larger INR difference (median about ₹5.3M) | about 45 |
| No candidate | 115 Atlas, 134 Quantum |

Under the 8 December rules, the 54 March rows and the 28 small-difference rows become matches with comments; trade-date differences remain flagged non-matches.

**PF-level realised P&L results:** Atlas realised P&L = Σ(`S`: +`ConValue`, `B`: −`ConValue`) by risk center and expiry month. Quantum = `Realized PnL at maturity in INR` on both legs excluding CTS. Both systems net to zero USD per risk center per month after the close-out, so the residual Atlas + Quantum should be zero, independent of the fixing rate.

| Counterparty | Residual Jan-Sep, `NSEFX` only | Including `SWPINTPL` |
| --- | ---: | ---: |
| RICE | −₹1 | ₹77,496,320 (equal to RICE sweep P&L) |
| FFS | ₹80 | about ₹0.65M |
| SUGAR | ₹210 | ₹404 |
| GRAINS | ₹12.31M (January ₹8.93M, July ₹3.52M) | −₹8.2M |
| OILS | ₹34.39M, spread over most months | ₹24.5M |

- Risk-center residuals offset in pairs within counterparties: FFS `1610002100` −₹31.87M versus `1640002300` +₹31.87M (April); wheat `2010004100` −₹23.68M versus corn `2010006800` +₹23.77M. The systems allocate some trades to different risk centers.
- Quantum-only risk centers: chana `2010004900` (₹1.59M) and meals `2210008600` (₹4.87M, September).
- **Probable:** the PF-level P&L check is a valid control when sweeps are excluded; it ties RICE, FFS and SUGAR.

**Limits:** Quantum cutoff is the September workbook while Atlas reflects the model's latest refresh; no common cutoff exists. October and November 2026 could not be tested. Open mark-to-market cannot be reconciled because Atlas has no market rate. Sweep, close-out and cancellation semantics are unresolved. The `Finance PF View` pivot columns I-M are misaligned by one row from OILS `2210008600` onward, producing false differences in the workbook. Nothing was rendered in the report.

**Residual drill-down, 8 December 2026:** the same exports were re-run (connection `IndiaRecon-20261208-64831`), applying the same-month maturity rule and a working 1 USD-equivalent amount tolerance (not approved). Temporary files were deleted afterwards.

- **OILS scope:** in Atlas, meals `2210008600` has only `COCUDAKL` commodity futures, and palm `2210008900` has USD/INR FX only in 2016 (current FX is `NSEMYR`). Both are excluded under the [OILS scope rule](./Guidebook_Business.md#2-scope-and-users), so the soya `2210008700` residual is ₹29.52M. Chana `2010004900` has no Atlas USD/INR FX after 2025.
- **Both systems net USD to zero** per risk center and month, so every residual comes from INR amounts. Regular treasury trades match; residuals arise only in the monthly lifecycle entries (rollover in, mid-month transfer, month-end close).
- **OILS (Probable root cause):** Quantum books each month's inter-platform hedge transfer as a deal in the OILS P&L. Atlas books it as `SWPINTPL` with memo "inter platform transfer of hedges" (spellings vary, including "Inter-Plateform"), same USD and rate, and closes it outside the `NSEFX` month-end close-out. USD × (Atlas month-end cancellation rate − transfer rate) gives ₹29.59M across January-September versus the ₹29.52M residual; every month agrees to within about ₹0.1M. In September, Quantum booked part of the transfer (USD 7.85M at 95.3474) under meals `2210008600`, which is the ₹4.87M meals residual.
- **GRAINS (Probable root cause):** Quantum books a mid-month deal; Atlas carries the same USD on the prior rollover date (a trade-date difference). The rate agrees in seven months; January (Atlas 90.28, Quantum 90.08, USD 44.6M, about ₹8.9M) and July (Atlas 94.66, Quantum 94.90, USD 15.2M, about ₹3.5M) do not, and these explain the GRAINS residual. The allocation of these lifecycle entries across GRAINS risk centers also differs between systems, producing the offsetting wheat/corn and `1710000200` residuals.
- **Implication:** `SWPINTPL` contains both Atlas-only sweeps (memo "sweep", 861 rows with 2026 maturity) and inter-platform transfers that exist in Quantum (9 rows). Excluding all `SWPINTPL` rows hides the transfers.

## 1.11 INR reconciliation v0.2.0 - 8 December 2026

**Environment:** the open `India_Atlas_V1_Quantum_Recon_Semantic` Desktop model, connection `IndiaRecon-20261208-64831` at `localhost:64831`.

- The calculated tables were changed in place with TOM and Calculate-refreshed. External sources were not refreshed.
- The live TMDL was exported and copied into the PBIP. A pre-change live TMDL and a PBIP zip were kept in the session folder for rollback.
- The report was validated with `pbi report validate --full`: 0 errors, 0 warnings. Every INR visual field reference was checked against the TMDL.
- The report was not reloaded or visually checked in Desktop.
- Design: [Design 2.1](./Guidebook_Design.md#21-inr-reconciliation-v020---8-december-2026).

**Population:** 2,089 Atlas rows and 892 Quantum rows, each counted once (DAX row-count check).

| Outcome | Rows | Flow types |
| --- | ---: | --- |
| Matched | 519 | Trade |
| Matched with comment | 135 | 99 Trade, 29 Rollover, 7 Inter-platform transfer |
| Aggregated match | 12 | 8 Atlas Rollover, 4 Quantum |
| Trade date difference | 120 | 60 Atlas (25 Trade, 18 Rollover, 14 Sweep, 3 Inter-platform transfer), 60 Quantum |
| Awaiting SME | 1,240 | 1,221 Sweep, 19 Month-end close-out |
| Atlas only | 127 | 119 Trade, 8 Rollover |
| Quantum only | 174 | Quantum deal |

**Matching results:**

- Matched rows hold both sides in one row. Every other outcome row is one system's record.
- Seven of the ten inter-platform transfers matched a Quantum deal with a comment. The other three (March, April, October) are trade-date differences.

**P&L by profit centre, January-November 2026** (Probable):

- OILS soya `2210008700`: unexplained is about ₹0 in all months except July (₹4,691), August (−₹25,000) and September (₹86,250). This confirms the [1.10 inter-platform explanation](#110-workbook-based-trade-and-pl-tests---8-december-2026) at month level.
- RICE and SUGAR: about ₹0.
- FFS: under ₹12k per month, except April (±₹31.87M between `1610002100` and `1640002300`). In April, Atlas USD is ±337,209, which indicates a reallocation between the two FFS centres.
- GRAINS: large January, February and July residuals, consistent with the rollover-rate differences in 1.10.
- Meals `2210008600`: Quantum-only, −₹4.87M in September.
- Including `SWPINTPL` worsens the residuals (RICE −₹77M), so it stays excluded from realised P&L.
- `Position Status`: 85 Closed, 6 Atlas USD open, 7 Quantum USD open, 4 Open in both.
- November is still open in Atlas, so its residual is not a P&L difference.

**Limits:**

- The 1 USD-equivalent tolerance is a working assumption.
- `Flow Type` relies on free-text memos.
- CTS deals and `SGP…` close-outs cannot be excluded from the SharePoint Quantum file.
- Awaiting SME rows have no rule.
- The October-November Quantum coverage comes from the SharePoint file only.
- The PBIP differs from the live model in 14 tables outside this change. The first report page has three field references that do not resolve in the PBIP (`QuantumFile` and `cmy50_sbox` `Profit/Risk Center`, `cmy50_sbox` `Sbox`).

## 1.12 Historical CTS and ticket check - 9 December 2026

**Method and source:** Read cached values with `openpyxl` from the reference-only [September P&L workbook](../PF%20wise%20-YTD%20PNL%20Data%20-%20SEP%2726.xlsx), `One PNL Report`, report date 30 September 2026. Filter rows with a nonblank `Deal No` and `Maturity_Date` from 1 January through 31 October 2026. Count CTS where `CASH/TOM/SPOT Deals` is `CTS Deal`; count `Ticket Number` values beginning `SGP`, grouped by `Counterparty` and maturity month. Count distinct deal numbers separately from currency-leg rows.

**Observed:** 422 CTS-flagged legs in this filtered workbook belong to `IN02-SERVICE`; none belong to the five currently in-scope counterparties. For October maturity, `SGP` tickets appear in 20 legs representing 10 distinct deals across FFS (2), GRAINS (3), OILS (3), RICE (1) and SUGAR (1). September-maturity `SGP` tickets are also present. The workbook is a September snapshot and can contain forward maturities; an `SGP` prefix alone does not establish the business treatment of each deal.

**Limits:** This is a reference workbook, not the daily P&L source; CTS flag and ticket availability or coverage in the current daily file was not checked. There was no common Atlas/Quantum cutoff or trade-level verification, and no CTS or ticket classification rule was applied. Do not interpret absence in this snapshot as absence in the daily source or later periods.

## 1.13 Dept 122 loaded-model mapping - 10 December 2026

**Environment and method:** after the user loaded `India_Atlas_V1_Quantum_Recon_Semantic` in Desktop, connected read-only with `pbi` connection `IndiaReconDept122` at `localhost:49725`. The model inventory contained the expected `allfut`, `cmy102_dept`, `QuantumFile`, and `DimRiskCenter` tables and 21 relationships. No refresh or source query was run; this records the loaded Desktop snapshot only.

**Lookup result:** filtering `cmy102_dept[cmy102_dept] = "0122"` returned two rows:

| Company | Dept | Description | Category | AltCode | Sbox | Profit/Risk Center | CompanyDeptKey |
| --- | --- | --- | --- | --- | --- | ---: | --- |
| IG | `0122` | `B0173 - Cash-Ccy - Yellow Peas` | `01` | `S017301` | `B0173` | `2010004900` | `IG|0122` |
| PG | `0122` | `B2375 - Cash-Ccy - Yellow Peas` | `01` | `S237501` | `B2375` | `2010004900` | `PG|0122` |

There was no I6/`0122` lookup row. Although the stored value is `0122`, not `122`, the lookup uses the full company-department key. The 16 April baseline label `IG / Grain Other Feed Grains` differs from the current `cmy102_descr` label `Cash-Ccy - Yellow Peas`; the user confirmed the profit center is correct, not that the historical company/status/activity questions are resolved.

**Loaded source rows and relationships:** `allfut` had 327 IG/`0122` rows at `2010004900`: 55 `NSEFX` and 272 `SWPINTPL`, all INR. No PG/`0122` rows were in `allfut`, consistent with the model's PG exclusion. Quantum had 18 USD/INR legs (9 deals: 9 USD and 9 INR) at the same center, under `IN02-GRAINS`; `DimRiskCenter` contained one `2010004900` row. Filtering `cmy102_dept` to IG/`0122` left all 2,212 Quantum rows visible, confirming the department filter does not propagate to Quantum. A shared center permits center-level cross-system filtering but does not prove trade matches or allocate Quantum records between IG and PG.

**Reproduction:** run against the intended loaded model with `pbi --json -c <connection> dax execute -`.

```dax
EVALUATE
SELECTCOLUMNS(
    FILTER(cmy102_dept, cmy102_dept[cmy102_dept] = "0122"),
    "Company", cmy102_dept[Company],
    "Dept", cmy102_dept[cmy102_dept],
    "Description", cmy102_dept[cmy102_descr],
    "Category", cmy102_dept[cmy102_category],
    "AltCode", cmy102_dept[cmy102_altcode],
    "Sbox", cmy102_dept[Sbox],
    "Profit/Risk Center", cmy102_dept[Profit/Risk Center],
    "CompanyDeptKey", cmy102_dept[CompanyDeptKey]
)
```

```dax
EVALUATE
SUMMARIZE(
    FILTER(allfut, allfut[Dept] = "0122"),
    allfut[Company], allfut[Dept], allfut[Instrument], allfut[Ccy],
    allfut[Profit/Risk Center],
    "Rows", COUNTROWS(allfut),
    "UniqueIds", DISTINCTCOUNT(allfut[Unique])
)
```

**Limits and next action:** loaded row counts do not establish current open-position status, source completeness, freshness, or the business treatment of the historical I6/LDCINOIL reference. Anamika/Arun should confirm the applicable company, activity/status, and business label; the profit center itself was confirmed by the user.

## 1.14 Quantum lot fields - 10 December 2026

**Environment and method:** In the open `India_Atlas_V1_Quantum_Recon_Semantic` Desktop model, `pbi` connection `IndiaReconDept122` at `localhost:49725`, restored `QuantumFile[Number of Lots]` and `QuantumFile[Open Lot]` and refreshed only `QuantumFile`, with user approval. The live metadata backup and working import are under `ignore\quantum-lot-before-20261210` and `ignore\quantum-lot-working-20261210`. A CLI TMDL diff before import showed only the two new columns and the `QuantumFile` partition changed; the same targeted definition changes were saved to the PBIP. The two source fields use numeric rather than integer conversion to avoid rounding fractional values.

**Observed:** After refresh, the model contained 2,230 Quantum legs for 1,115 deals and 44,797 Atlas rows. For maturities from 1 October 2026, both restored lot fields were populated but zero on all 460 retained Quantum legs: 179 USD and 179 INR legs for USD/INR, and 51 USD and 51 MYR legs for USD/MYR. In the loaded Atlas snapshot, all 143 October-onward `NSEFX` INR rows and all 50 `NSEMYR` MYR rows had nonzero `Lots`. These Quantum fields therefore do not establish comparable lot quantities for the observed FX population.

**Additional candidate checks:** Among 105 October-onward USD/INR pairs produced by the old development matching logic, each had one Atlas row identifiable by serial and unique and one Quantum USD leg. Atlas `Lots` equalled the absolute Quantum USD leg `FV1&FV2` within `0.000001` for 88 pairs and differed for 17. These old pairings are not independently validated; this is a candidate mapping for investigation, not proof of units or a reason to accept the 88 as matches.

For USD/MYR, an exploratory DAX comparison took 50 October-onward Atlas `NSEMYR`/MYR rows with nonblank center, value and rate and 51 Quantum USD/MYR MYR legs. Using the existing INR sign hypothesis (`B` +`ConValue`, `S` -`ConValue`), same center and maturity month, rate difference below `0.00000001`, and amount difference at most 100 MYR, 45 Atlas rows had one Quantum candidate each and five had none. Quantum-side uniqueness, pair orientation and business meaning were not established; these are not confirmed matches or an approved MYR mapping.

For the same maturity cutoff, numerical precision checks on 193 nonblank Atlas `NSEFX`/`NSEMYR` rates found 48 representable to at most two decimal places, 24 needing three, and 121 needing more than three. Of 460 Quantum legs with nonblank rates, 152 were representable to at most three decimal places, 306 needed four, and two needed more than four. The checks compare each number to `ROUND(rate, n)` with an absolute difference below `0.00000001`. They describe the minimum decimals needed to represent the loaded numeric value, not original displayed or stored precision; trailing zeros cannot be recovered.

**Rate columns:** Six calculated columns were added using `pbi` and a Calculate-only refresh: Atlas and Quantum rate truncated to two, three and four decimal places, with matching numeric display formats. A DAX check across 2,344 reconciliation rows found no deviations from `TRUNC` or blank-preservation errors. These columns are saved in the PBIP but do not change the existing match rules; they do not prove source precision.

**Legacy P&L warning:** With the user's selection to keep the page visible, `pbi visual set-container` updated its matrix, detail and two cards to state that the results are legacy and settlement is unverified. Report validation found zero errors and warnings. The saved report was not reloaded or visually checked in Desktop.

**Reproduction:** `pbi --json -c <connection> dax execute -`, after identifying the intended model:

```dax
EVALUATE
SUMMARIZECOLUMNS(
    QuantumFile[Currency Pair], QuantumFile[Currency],
    FILTER(QuantumFile, QuantumFile[MATURITY_Date] >= DATE(2026, 10, 1)),
    "Rows", COUNTROWS(QuantumFile),
    "Lots populated", COUNTROWS(FILTER(QuantumFile, NOT ISBLANK(QuantumFile[Number of Lots]))),
    "Lots nonzero", COUNTROWS(FILTER(QuantumFile, NOT ISBLANK(QuantumFile[Number of Lots]) && QuantumFile[Number of Lots] <> 0)),
    "Open populated", COUNTROWS(FILTER(QuantumFile, NOT ISBLANK(QuantumFile[Open Lot]))),
    "Open nonzero", COUNTROWS(FILTER(QuantumFile, NOT ISBLANK(QuantumFile[Open Lot]) && QuantumFile[Open Lot] <> 0))
)
```

**Limits at this check:** Counts are for retained loaded rows, not the complete unfiltered daily file. Quantum's selected filename and common source cutoff remain unverified. `allfut` was not refreshed; displayed partition timestamps were `10/12/2026 12:50:06 AM` for `allfut` and `10/12/2026 3:40:39 AM` for `QuantumFile`, with timezone not established. The pre-existing `FinalKey` error remains. The report structure passed `pbi report validate --full` with zero errors and warnings, but was not visually checked. At this earlier check, the new matching and version had not been implemented; see section 1.15 for the later development update. Neither restored field is an approved lot mapping.

## 1.15 Multi-currency development v0.3.0 - 10 December 2026

**Environment and method:** `pbi` connection `IndiaReconDept122` at `localhost:49725`, targeting the open India semantic model. The user approved development version `0.3.0` and full-model metadata import. Before the final calculated-partition import, a fresh live TMDL export matched the previous working export byte-for-byte; the import then differed only in the reconciliation partition expression. The backup is retained under `ignore\fx-recon-final-before-20261210`. A Calculate-only refresh completed with the new partition `Ready`. No Atlas or additional Quantum source refresh and no remote SQL query was run. A subsequent live export differed from the saved PBIP reconciliation definition only by an extra leading tab on expression lines. Other pre-existing live/PBIP divergences were not overwritten.

**Observed loaded snapshot:** 323 review rows comprise 84 exact candidates, 75 flagged candidates, 14 Atlas-only, 79 Atlas-review and 71 Quantum-only rows. The 159 paired rows contain 252 Atlas source rows and 230 selected Quantum comparison legs overall, equal to the respective selected source counts. Duplicate paired Atlas keys, duplicate paired Quantum keys, cross-currency pairs, paired rows without a consistent USD second leg, pre-October nonblank months and nonzero exact-candidate rate differences all counted zero. No selected source row had a blank month in this snapshot. These are development results, not verified business matches or source coverage.

**Synthetic checks:** applying the same matching expressions to fixtures produced exact for equal amounts/rates, close for a difference of exactly 100, and unmatched for 100.01 and 100.000000001. A nonzero rate difference of 0.000000001 was close rather than exact. The three-decimal `0.05` and four-decimal `0.005` boundaries were unmatched, while examples just below were close; truncated-rate comparison and an unknown two-decimal Quantum precision case behaved as designed. Duplicate exact candidates remained unmatched. A separate source-selection fixture retained missing compared legs, missing dates and deal IDs, unsupported-pair legs, and an in-scope USD leg whose INR leg was before the cutoff. These fixtures test implementation behavior, not finance approval.

**Report checks:** `pbi report validate --full` returned zero errors and warnings. All 35 review-table projections and four slicer projections were verified as columns in the live reconciliation table. The new page is the saved active page; the two superseded trade pages are hidden. The saved report was not reloaded or visually checked in Desktop.

**Reproduction:** identify the intended Desktop connection and run the following with `pbi --json -c <connection> dax execute -`. `COUNTROWS` returns blank for zero rows.

```dax
EVALUATE
VAR R = 'FX Trade Reconciliation'
VAR P = FILTER(R, [Outcome] IN {"Exact candidate", "Flagged candidate"})
VAR A = FILTER(ALL(allfut),
    (ISBLANK(allfut[Prompt Month]) || allfut[Prompt Month] >= DATE(2026, 10, 1)) &&
    allfut[Instrument] IN {"NSEFX", "NSEMYR", "SWPINTPL"})
RETURN ROW(
    "Rows", COUNTROWS(R),
    "Pairs", COUNTROWS(P),
    "Atlas source", COUNTROWS(A),
    "Atlas represented", COUNTROWS(FILTER(R, NOT [Outcome] IN {"Quantum review", "Quantum only"})),
    "Quantum represented", COUNTROWS(FILTER(R, NOT [Outcome] IN {"Atlas review", "Atlas only"})),
    "Invalid second leg", COUNTROWS(FILTER(P, [Quantum Other Leg Status] <> "One other leg")),
    "Pre-cutoff months", COUNTROWS(FILTER(R, NOT ISBLANK([Month]) && [Month] < DATE(2026, 10, 1))),
    "Nonexact exact rates", COUNTROWS(FILTER(P, [Outcome] = "Exact candidate" && [Rate Difference] <> 0))
)
```

For the Quantum source count, evaluate `QuantumBase` in the saved calculated-table expression before matching; it returned 230. Counts cover only the loaded and filtered model, not omitted raw-source rows.

**Limits:** Numeric precision is inferred, and USD/MYR and sign conventions need business validation. The source filename, common cutoff, complete populations, settled-P&L calculation and its one-sided slicer, rollover grouping/lot mapping, unsupported pairs and production acceptance remain unresolved. The legacy P&L is visibly labelled as settlement-unverified. The earlier 14-table live/saved divergence and pre-existing `FinalKey` error require separate resolution.

## 1.16 Hidden page and table cleanup - 10 December 2026

**Environment and method:** selected the open `India_Atlas_V1_Quantum_Recon_Semantic` Desktop engine at `localhost:63468` with `pbi` connection `IndiaReconInspection63468`. With user approval, backed up the three page folders, saved model definition and live TMDL export in the session workspace. Deleted `Page 1`, `DEV - INR reconciliation` and `DEV - Aggregate match review`; deleted `FinalKey`, `DealNumber`, `INR Aggregate Reconciliation`, `INR Aggregate Trade Details` and the aggregate table's orphaned auto-date table. The aggregate date variation and relationship required a single atomic operation using the installed pbi-cli backend. Nine aggregate measures and three relationships were removed with their tables. Desktop Save did not persist the externally modified model, so the same removals were made selectively in the saved TMDL without replacing other definitions.

**Checks:** `pbi database diff-tmdl` against both the pre-change live export and the pre-change saved definition reported exactly five tables and three relationships removed, with no changed surviving tables, relationships or model properties. `pbi report validate --full` returned zero errors and warnings. The two remaining pages are `DEV - INR P&L by profit centre` and `DEV - FX trade reconciliation`. Live DAX counts before and after were 333 FX rows, 2,352 INR reconciliation rows, 102 P&L rows and 14 month rows; both visible-page calculated partitions remained ready. No source refresh or remote SQL query was run. `developer_note` and README retain the development version `0.3.0`.

**Desktop check:** after the external changes were applied, Desktop showed only the two remaining tabs. Both pages rendered with data. Although the saved P&L visual definitions contain legacy and settlement-unverified title text, those warnings were not visible on the rendered page; do not treat that P&L as a validated settlement control. A subsequent saved diagram cleanup removed only the four deleted-table nodes; Desktop again showed the external-change notice.

**Limits:** Before cleanup the live and saved models differed in metadata across 14 tables; sampled differences included inferred data types. Other legacy tables and measures still reference absent older sources and were not part of the approved deletion. Source freshness, matching correctness and finance acceptance were not validated.

## 1.17 Independent FX scenarios - 10 December 2026

**Environment and method:** the selected open Desktop model at `localhost:63468`, connection `IndiaReconInspection63468`, and the saved PBIP report and model. The user approved development changes and OR selection semantics. The selector and independent indicators were added to the live model and selectively to the saved definition without replacing the pre-existing divergent model metadata. Calculated partitions were refreshed; no source refresh or remote SQL query was run.

**Checks:** on the initial hierarchy, live DAX on the loaded 333-row snapshot returned 333 rows with no selection, 79 for Atlas review, 23 for rollover OR sweep, 91 for Atlas-only OR Quantum-only, and 159 for exact candidate OR amount difference. After the user chose a flat list, DAX found 20 unique nonblank selector labels and returned 333 with no selection, 79 for Atlas review, 23 for rollover OR sweep, 91 for Atlas-only OR Quantum-only, and 152 for Atlas review OR amount difference. Each result matched its independently calculated expectation. `pbi report validate --full` on the saved flat-list report returned zero errors and warnings. The saved detail visual has the scenario measure filter at the visual-container root; the slicer binds to the selector's category column.

**Desktop check and limits:** the initial hierarchical report rendered after saved report changes were applied, and choosing Atlas review showed Atlas review rows in the detail visual. The hierarchy exposed `(Blank)` children under non-Atlas entries and initially appeared expanded, so the user chose a flat list. The flat list rendered with individual checkboxes after applying the external changes. Multiple simultaneous selections and clear/reset on the flat list still require end-to-end Desktop verification; further interaction was deferred while the user was using Desktop. These are snapshot checks, not source completeness or finance approval.

## 1.18 Controller comparison pages - 10 December 2026

**Environment and scope:** live Desktop model at `localhost:63468`, explicitly selected through `pbi` connection `IndiaReconInspection63468`, plus the saved PBIP report. Bee Kian Ong approved two additional controller pages, preserving the original page and including all unpaired records by default. This is a report-only change: no model writes, source refresh or remote SQL queries. README and the non-loaded `developer_note` retain the same development dependency values, version `0.3.0`.

**Confirmed loaded snapshot:** 333 reconciliation rows divide into 163 paired candidates (86 exact, 77 flagged) and 170 unpaired records (73 Quantum-only, 18 Atlas-only, 79 Atlas-review). The pairs have 163 distinct Atlas company/serial/unique combinations and 163 distinct Quantum deal/pair/currency/center combinations; none lack an Atlas unique ID or Quantum deal. No unpaired record contains identifiers from both systems. Suggested counterparts exist for 67 Quantum and 30 Atlas unpaired rows; suggestions do not establish matches.

**Category tests:** live DAX constrained to the paired outcomes returned 73 amount-difference rows, 13 trade-date-difference rows, 47 maturity-day-difference rows and no rate-difference rows. An earlier interim summary said 74 amount differences; the reproducible count is 73. All 163 pairs have the existing precision-review assumption flag. Applying `FX Scenario Visible` with `TREATAS` returned 73 for amount, 77 for amount OR trade date, and zero for rate differences, equal to independent predicates. A rate category with no rows is expected, not a missing-data fallback.

```dax
EVALUATE
VAR P =
    FILTER(
        ALL('FX Trade Reconciliation'),
        [Outcome] IN {"Exact candidate", "Flagged candidate"}
    )
VAR Visible =
    CALCULATETABLE(
        FILTER('FX Trade Reconciliation', [FX Scenario Visible] = 1),
        P,
        TREATAS({"Amount differs", "Trade date differs"}, 'FX Scenario Selector'[Category])
    )
RETURN
    ROW(
        "Actual", COUNTROWS(Visible),
        "Expected",
            COUNTROWS(
                FILTER(P, [Amount difference flag] = "Yes" || [Trade date difference flag] = "Yes")
            )
    )
```

**Saved report checks:** `pbi report validate --full` returned zero errors and warnings. Assert-based checks verified exactly one matched table and exactly two unmatched tables, positions within the canvas, unaggregated source-column bindings, hidden totals, existing scenario-measure filters, bidirectional `NoFilter` interactions between the two source tables, and fixed two/three/four-decimal comparison formats. All 77 new visual bindings resolve against the saved model columns; README and `developer_note` dependency values agree. The original FX page and its visual JSON were byte-for-byte unchanged during page generation. Four visible pages remain, with the original two followed by the two controller pages.

**Desktop check and limits:** Desktop displayed all four tabs and the matched page rendered with live data, adjacent amounts/rates and the development warning. The initial CLI `--comparison neq` generated `ComparisonKind: 1` (greater-than), visibly leaving negative differences unhighlighted; the two saved rules were first changed to `ComparisonKind: 5`, which is not a defined PBIR comparison kind, and then replaced with `Not(Comparison Equal 0)`. The stray `visual.json.bak` was removed from the report definition, and `pbi report validate --full` again returned zero errors and warnings. CLI formatting auto-sync reported missing `pywin32`; no dependency was installed. Native external-change application loaded the added pages, but subsequent UI actions were interrupted by user input. The final formatting/label polish, negative-difference highlighting, unmatched-page rendering, category multi-select/reset and table-selection independence still need end-to-end Desktop verification. Do not equate static/DAX checks with those unperformed UI checks.

Source filename, common cutoff, complete populations, production matching approval and comparable rollover lots were not revalidated. See the [page design](./Guidebook_Design.md#24-controller-comparison-pages---10-december-2026).

## 1.19 Matched-page matrix revision - 10 December 2026

**Environment and scope:** live Desktop model through `pbi` connection `IndiaReconInspection63468`, plus the saved PBIP. Bee Kian Ong changed `matchedPairs` to a tabular matrix, then approved the row order, subtotal removal and highlight rules below. This was a report-only edit.

**Observed in the saved matrix before the edit:** the format selectors still used table names such as `FX Trade Reconciliation.Amount Difference`, while the matrix fields are `Sum(...)`/`Min(...)`, so the amber highlight did not apply. Subtotal settings were absent, so matrix defaults would add rates and mixed-currency amounts. The ten row levels were unique per pair: 163 matrix rows for 163 pairs.

**Confirmed live differences (paired rows):** 73 nonzero amount differences, 42 negative and 31 positive. By size, 35 are 1 or less, 20 are above 1 up to 10, and 18 are above 10 (largest 92.78). None are below 0.005. Rate and truncated-rate differences are zero for all 163 pairs. No tolerance is approved, so any nonzero difference is highlighted.

**Applied and checked:** rows reordered to Month > Risk Center > Currency Pair > Ccy > Outcome > Quantum deal > Atlas co. > Atlas serial > Atlas unique; Comment moved to values as `Min`. Row and column subtotals are off. Amount difference has red font below zero and blue above zero. The Atlas trade date and maturity have an amber background when their flags are `Yes`. An assert-based script confirmed the row order and that all 19 format selectors resolve to matrix fields; `pbi report validate --full` returned no errors or warnings. Desktop rendering of the highlights, especially rules based on flag fields that are not in the visual, has not been checked.

## 1.20 USD notional comparison - 14 December 2026

**Decision and environment:** Bee Kian Ong approved replacing the former P&L page with a clearly labelled USD notional comparison, 2026 YTD, USD/INR only, using signed Atlas lots and Quantum's USD leg. The inclusive USD 1 tolerance applies only to existing paired candidates, not aggregate differences. Inspected both the saved project and the open Desktop model through named `pbi` connection `IndiaRecon-PnL-20261214` at `localhost:52972`; identify the intended instance again before repeating. The brief's evidence cutoff remains 23 November 2026.

**Method:** exported live TMDL backups, applied a working live export whose only changed table was `FX Trade Reconciliation`, and ran a Calculate-only refresh of that table. Updated the corresponding local table and PBIR definitions. No source refresh, remote SQL query or publication was performed. Before import, a second live export was byte-identical to the first. A final CLI TMDL diff confirmed no other changed tables, model properties, relationships or existing measures/columns. Existing unrelated worktree changes were retained. README and the non-loaded `developer_note` retain identical dependency values, version `0.3.0`.

**Confirmed checks:**

| Check | Result and limit |
| --- | --- |
| Loaded source counts | 44,805 Atlas rows and 2,242 Quantum currency legs, unchanged. These are retained rows, not source-completeness evidence. |
| 2026 USD/INR population | 2,104 Atlas records and 900 Quantum USD legs are each represented once: 636 paired candidates plus 1,732 unpaired source records. |
| Signed USD conservation | Atlas signed totals match the native Buy/Sell-signed lots exactly; Quantum differs from its native USD-leg sum by less than USD 0.000001, a floating-point summation effect. The numeric test precision is not a business tolerance. No missing USD inputs were found in this snapshot. |
| Zero-INR edge case | IG serial `26383` is a sell with USD 1 lot and INR 0 `ConValue`. The original INR-sign shortcut failed conservation by USD 1. Signing directly from source Buy/Sell fixes it; no INR sign is used to infer USD direction. |
| Paired check | All 636 existing USD/INR paired candidates are within inclusive USD 1; none is above. This does not confirm the candidate matches or approve aggregate differences. |
| Boundary fixtures | Seven cases passed using the actual saved `USD Pair Check` expression: +1, -1, 0.9999, +1.0001, -1.0001, missing paired amount, and an unpaired row. No rounding is applied before the USD 1 comparison. |
| Earlier FX pages | October-onward outcomes remain 86 exact, 77 flagged, 18 Atlas-only, 79 Atlas-review and 73 Quantum-only. All earlier-page visual definitions match the pre-change backup; explicit page filters preserve October onward, including missing-month review rows. |
| Report definition | `pbi report validate --full` returned zero errors and warnings. Assertions checked all 13 new visuals, resolved model bindings, three slicers, in-canvas positions, absence of the category selector and removal of legacy INR P&L bindings. |
| Position presentation | Net-flat and open/source-review groups are separate. Assertions checked 24 month/classification buckets and confirmed both net-flat sums are zero at cents precision. No USD 1 aggregate pass/fail is applied. |
| Desktop rendering | Applied native external changes. Cards, group tables and paired detail rendered. The initial paired-table conditional-format expression produced an invalid implicit projection; using `Min(USD Pair Check)` in the formatting condition resolved the visual data error. |

**Reproduction:** [validate_usd_notional.dax](../query/validate_usd_notional.dax) is a read-only regression query. With the verified named connection, run `pbi -c <connection> --json dax execute --file .\query\validate_usd_notional.dax`; the expected result is **zero failed-check rows**. It checks row/amount conservation, missing inputs, paired classification and the absence of tolerance results on unpaired records.

**Interpretation and limits:** USD lots and the other leg are principals, not realised P&L. Source realised USD includes both converted currency legs; October's native USD legs net to approximately zero while both realised legs total USD 1,997,211.91. The investigated maturity FX factors are not used in the approved notional page. Settlement, source filename/common cutoff, completeness and production finance approval remain unverified. Naturally occurring above-USD-1 paired rows were absent, so the amber exception color was not observed on a real exception. Slicer multi-select/reset and table-selection independence were checked through definitions and filtered DAX, not completed end-to-end in Desktop. The outstanding settled-P&L control is not delivered by this page.

**Follow-up, 14 December 2026:** the month slicer was rebound from the text `USD Maturity Month` column to `FX Trade Reconciliation[Month]`, the field used by the month slicers on the other three FX pages. `pbi report validate --full` returned zero errors/warnings, and `validate_usd_notional.dax` returned zero failed checks on `localhost:52972`. Live recheck: 636 paired checks within USD 1 (one at exactly 1.00), none above, no sign mismatches; groups were 2,199 net-flat, 138 open/review and 31 source-input review rows.

## 1.21 USD P&L page - 14 December 2026

**Environment:** open Desktop model through named `pbi` connection `IndiaSemantic52972` at `localhost:52972`, window `India_Atlas_V1_Quantum_Recon_Semantic`. All checks are read-only DAX except the five measures created live; the same definitions are in local TMDL.

| Check | Result and limit |
| --- | --- |
| Single rate per month | Each maturity month from January 2026 to February 2027 has one maturity date, one `FX_Fwd_Factor` and one `Discount Factor`. Discount factor is 1 up to November 2026; December is 0.99757. |
| Quantum formula | `(USD leg + INR leg / FX_Fwd_Factor) × DF` equals `Realized PnL at maturity in USD` for every month from January to November and `Today MTM` from December 2026 to February 2027, within USD 0.01. 2026 total −1,698,444.64 equals native realised + MTM within USD 0.001. The risk-center split loses no Quantum rows. |
| Atlas cross-check | January Atlas − Quantum = −216,245.45, consistent with the existing INR residual ÷ 91.9875. |
| 2026 page totals | Quantum −1,698,444.64; Atlas −2,749,474.99; difference −1,051,030.35; Quantum YTD reference −2,187,833.19. |
| Review exceptions | April: risk centers 1610002100 / 1640002300 hold offsetting Atlas USD ∓337,209 (differences ±1,419). June: 2010006800 Atlas USD −1.00008, a rounding-level open. November: 2210008700 still holds **Atlas USD −19,205,133** while Quantum is flat (difference −554,944), and 1610002100 holds −120,171. |
| Slicer | Filtering risk center 2210008700 returns that center only (difference −905,931.67 for 2026). |
| Report | `pbi report validate --full`: zero errors and warnings. |

**Limits:** the Atlas valuation uses Quantum rates (development rule, not finance-approved). Desktop rendering was not checked, because the report was changed in files while Desktop was open. Open-after-maturity uses the existing USD 1 `Position Status` threshold, so June's USD 1.00008 is flagged.

# 2. Outstanding validation

- Confirm the governed Quantum artifact and its equivalence, if any, to the internal workbook.
- Obtain an approved SQL scope and current Atlas extract; agree a common source cutoff before comparison.
- Obtain a business-checked Atlas/Quantum trade and a cancellation example, including expected results.
- Validate raw-source exclusions, duplicate keys, currency-leg signs and units, lifecycle status, mappings, and approved tolerances.
- Test file selection beyond ten matches and confirm the actual selected source filename and report date.
- Validate in-scope October-onward transfer and lifecycle treatment against source evidence. The January-September observations in [section 1.10](#110-workbook-based-trade-and-pl-tests---8-december-2026) remain historical; the user reports those maturities were reconciled manually and excludes them from the current reconciliation.
- Validate the [10 December working direction](./Guidebook_Business.md#22-10-december-2026-questionnaire-direction) against source-backed cases: exact comparable rollover lots, 100-unit amount boundary and flags, currency coverage, and the still-unimplemented one-sided-deal slicer. The synthetic checks in section 1.15 are not business sign-off.
- Confirm Dept 122 company, status/activity, and the loaded Cash Yellow Peas description against the historical mapping; the loaded profit center `2010004900` is user-confirmed. See [section 1.13](#113-dept-122-loaded-model-mapping---10-december-2026).
- Verify Desktop multi-selection, mixed selections and clearing the flat scenario slicer. See [section 1.17](#117-independent-fx-scenarios---10-december-2026).
- Finish Desktop checks for both controller pages after applying external changes: final formatting including negative differences, category multi-select/reset, suggested-counterpart True/False/clear, and independent Quantum/Atlas table selection. See [section 1.18](#118-controller-comparison-pages---10-december-2026).

See the [delivery guidebook](./Guidebook_Delivery.md) for action ownership and acceptance gates.
