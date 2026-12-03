# India Atlas V1-Quantum FX Reconciliation - Validation

# Table of Contents

- [1. Validation results](#1-validation-results)
  - [1.1 Live model inspection - 2 December 2026](#11-live-model-inspection---2-december-2026)
  - [1.2 Workbook inspection - 2 December 2026](#12-workbook-inspection---2-december-2026)
  - [1.3 File-selection change - 2 December 2026](#13-file-selection-change---2-december-2026)
  - [1.4 Sugar exclusion - 3 December 2026](#14-sugar-exclusion---3-december-2026)
  - [1.5 IS and J3 inclusion - 3 December 2026](#15-is-and-j3-inclusion---3-december-2026)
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

# 2. Outstanding validation

- Confirm the governed Quantum artifact and its equivalence, if any, to the internal workbook.
- Obtain an approved SQL scope and current Atlas extract; agree a common source cutoff before comparison.
- Obtain a business-checked Atlas/Quantum trade and a cancellation example, including expected results.
- Validate raw-source exclusions, duplicate keys, currency-leg signs and units, lifecycle status, mappings, and approved tolerances.
- Test file selection beyond ten matches and confirm the actual selected source filename and report date.

See the [delivery guidebook](./Guidebook_Delivery.md) for action ownership and acceptance gates.
