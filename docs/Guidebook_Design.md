# India Atlas V1-Quantum FX Reconciliation - Design

# Table of Contents

- [1. Design status](#1-design-status)
- [2. Current PBIP findings](#2-current-pbip-findings)
  - [2.1 INR reconciliation v0.2.0 - 8 December 2026](#21-inr-reconciliation-v020---8-december-2026)
  - [2.2 Multi-currency development view v0.3.0 - 10 December 2026](#22-multi-currency-development-view-v030---10-december-2026)
  - [2.3 Independent FX scenarios - 10 December 2026](#23-independent-fx-scenarios---10-december-2026)
  - [2.4 Controller comparison pages - 10 December 2026](#24-controller-comparison-pages---10-december-2026)
  - [2.5 USD notional comparison - 14 December 2026](#25-usd-notional-comparison---14-december-2026)
  - [2.6 USD P&L page - 14 December 2026](#26-usd-pl-page---14-december-2026)
- [3. Recommended design](#3-recommended-design)
- [4. Minimum Power BI outputs](#4-minimum-power-bi-outputs)

**Working baseline:** [Guidebook index](./India_Atlas_V1_Quantum_FX_Recon_Guidebook.md). This is a development design, not an approved rule set.

**Requirement changes, 9-10 December 2026:** the [latest working direction](./Guidebook_Business.md#22-10-december-2026-questionnaire-direction) supersedes conflicting earlier proposals, including the review-only amount ceiling. Section 2.1 describes the historical v0.2.0 implementation; section 2.2 describes the partial v0.3.0 development implementation.

**Quantum lot and rate investigation, 10 December 2026:** the two lot fields were restored to `QuantumFile`, but their loaded in-scope FX values were all zero. They do not yet support the requested rollover lot comparison; see [validation 1.14](./Guidebook_Validation.md#114-quantum-lot-fields---10-december-2026). Six calculated columns on `INR Reconciliation` provide each system's rate truncated to two, three and four decimal places; these do not recover source precision or change the legacy matching.

# 1. Design status

The current PBIP artifacts are useful development evidence, but they do not prove production correctness. The brief says the initial Atlas extraction returned stale IR/IG data and no I6 data, while A3 was current. This should be treated as a source-identification problem, not evidence of no India FX activity.

# 2. Current PBIP findings

- The earlier model's `Atlas V1` partition queries `ITASApplication.ag_trs01` and filters `trs01_mdate >= 20250101`. See [`Atlas V1.tmdl`](../Atlas%20vs%20Quantum%20Reconciliation%20-%20Atlas%20v1.SemanticModel/definition/tables/Atlas%20V1.tmdl).
- `Atlas Full Key` is constructed from department, normalized traded ROE, maturity date key, and rounded Atlas deal amount.
- `Quantum Full Key` is constructed from department code, normalized contract rate, maturity date key, and Quantum deal amount. See [`Quantum PNL.tmdl`](../Atlas%20vs%20Quantum%20Reconciliation%20-%20Atlas%20v1.SemanticModel/definition/tables/Quantum%20PNL.tmdl).
- Current match flags use exact equality of the two full-key strings.
- Missing or non-unique keys can create false unmatched or ambiguous results.

**Implementation gate:** do not label the current exact-key result as a finance control until the Atlas population, Quantum equivalence, key uniqueness, and business rules are validated.

In the newer live model, the `QuantumFile` import selects the first worksheet, skips three rows, derives a profit/risk center and filters out blank derived centers, then filters entity to `IN02-FINPF-HEDGE`. Its key combines derived risk center, maturity date, `FV1&FV2`, and contract rate; this is a leg-level key and is not unique in the inspected snapshot. The calculated `FinalKey` partition reported a missing `Atlas V1` table. See [dated validation](./Guidebook_Validation.md) and the local [`QuantumFile.tmdl`](../India_Atlas_V1_Quantum_Recon_Semantic.SemanticModel/definition/tables/QuantumFile.tmdl).

On 2 December 2026 the inspected live M query requested up to ten matching SharePoint items without server-side ordering, then sorted that subset by filename. The subsequent project change requests `FileLeafRef desc` and the top one item from SharePoint. Filename order represents the newest report only if matching files use a consistent date-sortable naming convention. A targeted live refresh succeeded; the selected filename remains unverified. Retained rows cannot reveal how many source rows were removed by the profit/risk-center filter. See the [validation guidebook](./Guidebook_Validation.md) for the dated evidence.

**Earlier scope implementation, 3 December 2026 (superseded):** sugar was removed from the Quantum counterparty allowlist while Atlas remained restricted to I6, IG, and IR. See the [historical validation](./Guidebook_Validation.md#14-sugar-exclusion---3-december-2026).

**Current scope implementation, 3 December 2026:** `allfut` permits I6, IG, IR, IS, and J3; PG remains excluded. `QuantumFile` permits `IN02-GRAINS`, `IN02-OILS`, `IN02-RICE`, `IN02-SUGAR`, and `IN02-FFS` within entity `IN02-FINPF-HEDGE`. The shared department lookup and `varCmy50` already request IS and J3, so their definitions are unchanged, including existing PG lookup coverage. No new date or instrument filters were added. See the [scope decision](./Guidebook_Business.md#2-scope-and-users), [company mapping](./Guidebook_Data_Mapping.md#3-current-model-fields), and [validation](./Guidebook_Validation.md#15-is-and-j3-inclusion---3-december-2026). Refresh is required to load the expanded population.

**Department and risk-center relationships, 3 December 2026; Dept 122 checked 10 December:** `CompanyDeptKey` combines trimmed, uppercased company and department text in both `cmy102_dept` and `allfut`; blank components yield a blank key. `DimRiskCenter` contains distinct nonblank centers from `cmy102_dept` and `QuantumFile`. Active one-to-many, single-direction relationships filter `cmy102_dept` and `QuantumFile` from `DimRiskCenter`, and filter `allfut` from `cmy102_dept`. Use the risk-center dimension for cross-system filtering. A department filter does not filter Quantum, and a shared center does not justify allocating Quantum values to individual departments. In the loaded snapshot, IG/`0122` and PG/`0122` both map to `2010004900`, but only IG is present in `allfut`; Quantum has 9 USD/INR deals at that center. See the [Dept 122 mapping](./Guidebook_Data_Mapping.md#33-dept-122-loaded-model-observation---10-december-2026) and [validation](./Guidebook_Validation.md#113-dept-122-loaded-model-mapping---10-december-2026).

**Sign-adjusted key, 3 December 2026:** a separate calculated Atlas comparison key implements the [development mapping](./Guidebook_Data_Mapping.md#3-current-model-fields) without replacing the original key or refreshing the external sources. No report visual or matching table is wired to it; the existing `FinalKey` error remains. See [validation](./Guidebook_Validation.md#17-sign-adjusted-comparison-key---3-december-2026).

The next four paragraphs (4 December 2026) describe version 0.1.0. They are kept for history and are superseded by [section 2.1](#21-inr-reconciliation-v020---8-december-2026).

**INR reconciliation development page:** `DEV - INR reconciliation` uses new calculated tables rather than the existing `FinalKey`. Direct candidates pair one Atlas INR row with one Quantum INR leg only when the risk center, prompt/maturity month, signed amount rounded to three decimals, and rate rounded to five decimals form a unique key on each side. Missing inputs and ambiguous keys are separate review outcomes. Trade-date differences are flagged, not excluded.

The separate conversion review derives INR as negative Quantum USD multiplied by the contract rate, and requires one INR and one USD leg per deal in the loaded USD/INR source, consistent leg details, and a unique conversion key. Its candidates remain in the no-direct-candidate counts; do not add conversion counts to those totals. The page shows recorded and calculated INR and their difference, not an approved tolerance or financial impact. MYR is unchanged.

The initial page filter selects September-December 2026. Clear or edit the **page filter** before using the month slicer for other months or blank-month input exceptions. The table shows the Atlas settlement date separately from maturity and does not determine actual open/settled status. These candidate rules and source completeness remain unapproved; see the [dated validation](./Guidebook_Validation.md#18-inr-development-reconciliation---4-december-2026).

**Development detail layout, 4 December 2026:** a combined candidate table shows direct and converted candidates with a match-type slicer. Separate Atlas and Quantum exception tables retain no-direct-candidate, ambiguous-key, and missing-input rows. `IsNoCandidate` identifies the existing no-direct-candidate outcomes; `IsAmbiguous` identifies the existing ambiguous outcomes; `IsConvertedtoINR` flags conversion-review candidates. Converted candidates intentionally appear both in the combined table and in each applicable no-direct exception table. Ambiguity explanations show the counts of Atlas and Quantum rows sharing the key; missing-input explanations list fields to review, not a confirmed root cause. The match-type slicer affects the combined table, not the exception tables or summary cards. The previous converted-details visual is hidden rather than removed. See [validation](./Guidebook_Validation.md#18-inr-development-reconciliation---4-december-2026).

**Aggregate review page, 4 December 2026:** `DEV - Aggregate match review` is a development-only residual fallback. It groups eligible Atlas rows by expiry month and Quantum INR legs by maturity month, risk center, five-significant-figure rate bucket, and signed side, then compares summed signed INR after rounding to 0.001. Direct and conversion-review candidates are excluded; ambiguous-key rows are included only with required inputs, while missing-input and zero-amount rows are excluded. Equal aggregate buckets are candidates, not confirmed trade matches. The page has no fixed month filter; use its month slicer to select a period. See [validation](./Guidebook_Validation.md#19-aggregate-match-review---4-december-2026).

**Aggregate outcome sections, 4 December 2026:** the page separates equal-total candidate buckets into a matrix with the hierarchy month, risk center, rate bucket, signed side, source system, and source trade ID. Its values show signed source amount at system/trade levels and the source rate at trade-ID level. Atlas IDs display both Serial and Unique; Quantum IDs display Deal No. The matrix lists each system's contributing rows separately and does not pair Atlas and Quantum trades. The Atlas and Quantum unmatched tables remain separate; unequal-total buckets intentionally appear in both at bucket grain. The month slicer opens with all months available and filters all three views. Equal-total buckets remain development candidates, not confirmed matches. See [validation](./Guidebook_Validation.md#19-aggregate-match-review---4-december-2026).

## 2.1 INR reconciliation v0.2.0 - 8 December 2026

Implements the [section 3.4](#34-proposed-two-level-control---8-december-2026) design, as approved for development by Bee Kian Ong on 8 December 2026. The tolerance and SME rules are still working assumptions. Results are in [validation 1.11](./Guidebook_Validation.md#111-inr-reconciliation-v020---8-december-2026).

**Population:** Atlas `allfut` rows with instrument `NSEFX` or `SWPINTPL`, currency INR and prompt month from January 2026. Quantum `QuantumFile` USD/INR INR legs with maturity from January 2026. One row per Atlas Serial/Unique and per Quantum Deal No. Atlas signed INR is `B` +`ConValue` and `S` −`ConValue`. The month is the Atlas prompt month, which equals the expiry month, or the Quantum maturity month.

**`INR Reconciliation` (calculated table).** This replaces `INR Candidate View` and `INR Converted Candidates`, which were deleted with their relationships. The comparison key is risk center | maturity month | trade date | rate rounded to 4 dp. Each row receives one `Outcome`:

| Tier | Rule | Outcome |
| --- | --- | --- |
| 1 | Same key and INR equal to 2 dp; duplicates are paired in order | Matched, if the maturity date is the same and the flow is a trade. Otherwise Matched with comment |
| 2 | Same key and sign, INR difference ≤ the rate (1 USD equivalent), nearest pair | Matched with comment |
| 3 | Key-group sums agree within the rate | Aggregated match |
| 4 | Same center, month, rate and amount within the rate, but a different trade date | Trade date difference. Not matched; the comment cites the counterpart |
| - | Remaining Atlas sweeps and month-end close-outs | Awaiting SME |
| - | Anything else | Atlas only / Quantum only |

`Flow Type` is derived from the Atlas memo (lower-cased, spaces and hyphens removed):

| Memo contains | Flow Type |
| --- | --- |
| `interplat` | Inter-platform transfer |
| `clos`, `cloas` or `cancel` | Month-end close-out |
| `swe` | Sweep |
| `roll` | Rollover |
| No match, other `SWPINTPL` | Sweep |
| No match, other instruments | Trade |

Quantum rows are labelled `Quantum deal`. `Match Tier`, `Comment` and `INR Difference` explain each result. The aggregate tables now group by trade date instead of signed side. They take only the outcomes Aggregated match, Atlas only, Quantum only and Trade date difference.

**`INR PnL Reconciliation` (calculated table).** This is the headline control: one row per risk center and month. Atlas realised INR is the sum of `NSEFX` signed INR; `SWPINTPL` is excluded. Quantum realised INR is the sum of the INR legs.

- Residual = Atlas − Quantum. Both use the same sign: +INR is received.
- Inter-platform effect = Σ inter-platform transfer INR × (that month's Atlas close-out rate ÷ transfer rate − 1).
- Unexplained = Residual − Inter-platform effect.
- `Position Status` flags months where either system's USD net (−INR ÷ rate) exceeds 1 USD. Their residual is not a P&L difference.

The table filters `INR Recon Month` through `INRPnlMonth`.

**Report:**

- `DEV - INR reconciliation`:
  - Outcome cards and an `Outcome` slicer.
  - A matched table.
  - Atlas and Quantum unmatched tables, filtered by outcome and by `Flow Type` = / ≠ `Quantum deal`.
  - The page filter defaults to maturity months 2026-01 to 2026-11. The hidden converted-details visual was removed.
- `DEV - Aggregate match review`: unchanged except that signed side is now trade date.
- New `DEV - INR P&L by profit centre`:
  - Residual and unexplained cards.
  - A risk center × maturity month matrix of the five P&L measures.
  - A month-end detail table with `Position Status`.
  - The same month slicer and Jan-Nov page filter.

## 2.2 Multi-currency development view v0.3.0 - 10 December 2026

The separate [`FX Trade Reconciliation`](../India_Atlas_V1_Quantum_Recon_Semantic.SemanticModel/definition/tables/FX%20Trade%20Reconciliation.tmdl) calculated table and `DEV - FX trade reconciliation` page are development candidates, not an approved finance control. The page has month, risk-center, currency-pair and scenario slicers and a 35-column review table. The legacy P&L page remains visible, but its settlement-unverified warning text did not render in the Desktop check; see [validation 1.16](./Guidebook_Validation.md#116-hidden-page-and-table-cleanup---10-december-2026).

**Cleanup, 10 December 2026:** the user approved removing the three hidden pages, the broken `FinalKey` and `DealNumber` tables, the two aggregate review tables and their orphaned auto-date table. `INR Reconciliation` and `INR Recon Month` remain because the visible legacy P&L depends on them. See [validation 1.16](./Guidebook_Validation.md#116-hidden-page-and-table-cleanup---10-december-2026).

- Population: loaded Atlas `NSEFX`, `NSEMYR` and `SWPINTPL` rows by prompt month and Quantum legs by maturity from October 2026; missing month is retained for review because its scope is unknown. Upstream source filters still apply. The selected filename, coverage and common cutoff are not established.
- Mappings: INR and the explicitly flagged MYR development mapping compare signed Atlas `ConValue` against the corresponding Quantum currency leg. Supported pairs also require exactly one consistent USD leg. Other pairs and missing or ambiguous inputs remain review items; see [mapping 3.4](./Guidebook_Data_Mapping.md#34-multi-currency-development-fields-v030---10-december-2026).
- Matching: same center, pair, maturity month and sign; unique exact amount/rate candidates first. A remaining unique candidate may be flagged when the amount difference is at most 100 currency units and rates are equal, or the truncated rate difference is strictly below `0.05` for a numerically three-decimal Quantum rate or `0.005` for four decimals. Numeric precision inference cannot recover trailing zeros. Trade-date and maturity-day differences are flagged. Candidates with multiple alternatives are not automatically paired.
- Atlas memo/instrument classifications are provisional. Rollovers, sweeps, close-outs and transfers remain review-only; no rollover aggregation or exact-lot matching is implemented. Possible counterparts are suggestions, including different centers, not cross-center matches.
- Settled P&L, its one-sided-deal slicer, validated rollover groups, unsupported currency mappings, source completeness and finance acceptance remain outstanding. The legacy P&L page is not a validated settlement control.

See [validation 1.15](./Guidebook_Validation.md#115-multi-currency-development-v030---10-december-2026) for the loaded snapshot and test limits.

## 2.3 Independent FX scenarios - 10 December 2026

The FX detail page replaces its outcome slicer with a disconnected [`FX Scenario Selector`](../India_Atlas_V1_Quantum_Recon_Semantic.SemanticModel/definition/tables/FX%20Scenario%20Selector.tmdl). The flat list includes an `Atlas review` option for all review rows and separately labelled rollover, sweep, close-out, transfer, SWPINTPL and other-review options. Memo indicators use normalized memo text; SWPINTPL uses the instrument. A row can have multiple indicators, and none confirms the underlying business classification.

Other selectable entries cover the five non-Atlas-review outcomes, no unique eligible match, amount, rate, trade-date and maturity-day differences, suggested counterpart, mapping review and rate precision review. Mapping review includes USD/MYR and comments mentioning mapping; precision review indicates a populated precision assumption. Comparison flags report `Yes`, `No` or `Not comparable` when either input is missing. These are development indicators, not approved exception or materiality rules.

The detail table's hidden `FX Scenario Visible` measure applies **OR** across selected entries; a row is shown if any selection applies, and clearing the slicer shows all rows subject to other filters. It affects the FX detail visual, not an entire model-wide control. The user chose a flat list after the native hierarchy displayed `(Blank)` children under non-Atlas entries. See [validation 1.17](./Guidebook_Validation.md#117-independent-fx-scenarios---10-december-2026).

## 2.4 Controller comparison pages - 10 December 2026

**Approved development layout:** Bee Kian Ong, 10 December 2026, approved adding two pages while preserving `FX trade reconciliation`, including all unpaired records by default with a suggested-counterpart filter. This does not approve finance matching rules.

- **FX matched comparison:** page scope is `Exact candidate` or `Flagged candidate`. Bee Kian Ong changed the pair table to a tabular matrix on 10 December 2026. Rows are Month > Risk Center > Currency Pair > Ccy > Outcome > Quantum deal > Atlas co. > Atlas serial > Atlas unique, giving one row per existing pair; Comment is a value column. Row subtotals and the grand total are off because they would add rates and mixed currencies. Quantum and Atlas amounts, rates and dates sit next to each other; differences are Atlas minus Quantum. Highlights (approved 10 December 2026, no tolerance): amber background on any nonzero amount or rate difference; red font when Atlas is below Quantum and blue when above; amber on the Atlas trade date or maturity when its difference flag is `Yes`. Month, risk-center and currency-pair dropdowns apply to the page. A separate category dropdown reuses `FX Scenario Selector` and `FX Scenario Visible`, with OR selection across exact/flagged, amount, rate, trade-date, maturity-day, mapping and precision review. Clearing it restores all pairs. Dates, comments, other-leg values and adjacent two/three/four-decimal rate comparisons remain available by horizontal scrolling.
- **FX unmatched review:** page scope is `Atlas only`, `Atlas review`, `Quantum only` or `Quantum review`. Exactly two tables show Quantum comparison legs above Atlas records. Each table has its own source-outcome filter; shared month, center, pair, outcome and `Counterpart suggested` dropdowns filter both. The latter defaults to all; `True` keeps suggested counterparts and `False` keeps records without suggestions. Table selections do not filter the other table or the slicers. All Atlas review flows remain included by default.
- Original report pages, source queries, matching expressions, model metadata and version `0.3.0` are unchanged. Table totals are disabled: summing unlike currencies, rates or identifiers would mislead. Tables retain source IDs without aggregation.
- The visible precision warning is deliberate: `Rate precision review` indicates an assumption, not necessarily a differing rate, and can apply to exact candidates. Scenario counts overlap and must not be added together. Suggested counterparts may be at other centers and are not matched pairs; align shared filters manually without interpreting row position as a pairing.

See [validation 1.18](./Guidebook_Validation.md#118-controller-comparison-pages---10-december-2026) for the loaded snapshot and checks. Source completeness, comparable rollover lots and production acceptance remain outside this report-layout change.

## 2.5 USD notional comparison - 14 December 2026

Implements the [14 December development decision](./Guidebook_Business.md#23-usd-notional-review-decision---14-december-2026). The former `P&L` tab (`inrPnlDev`) is renamed **USD notional comparison** and explicitly states **NOT realised P&L**. The old INR model tables and measures remain; only their page visuals are replaced.

- **Population:** 2026 maturity months, January through the current December month, USD/INR only. The shared `FX Trade Reconciliation` calculated partition starts at January 2026; all three earlier FX pages have an explicit October-onward page filter, retaining missing-month review rows. Source queries, candidate rules and the report/model dependency version `0.3.0` are unchanged.
- **Amounts:** signed Atlas USD lots versus the unique consistent Quantum USD leg; see [canonical lineage](./Guidebook_Data_Mapping.md#35-usd-notional-review---14-december-2026). All review flows and one-sided records remain in aggregate positions. No FX-rate conversion is used.
- **Trade check:** only existing exact/flagged candidate pairs receive `Within USD 1` or `Above USD 1`, based on the unrounded absolute signed USD difference. Missing paired inputs receive `Review - missing USD`; other records are `Not paired`. This is a supplemental USD check, not a new pairing algorithm or rollover-lot approval.
- **Group presentation:** risk-center/maturity-month positions are classified using the complete loaded source population, not selected paired trades. `Net-flat - settlement unverified` requires both signed USD positions to round to zero at cents precision, with both sources present and valid. This is not a USD 1 aggregate tolerance. Nonzero positions are `Open / review`; absent sources or missing direction/amount/group inputs are explicit review groups. None is labelled settled.
- **Layout:** 1800 x 1100, matching the controller pages' navy/white/pale-background style. Three dropdowns filter all visuals, bound to the same `Month`, `Risk Center` and `Currency Pair` fields as the other FX pages (the category selector is intentionally omitted). Four cards show paired checks within/above USD 1, unpaired records and USD-input review rows. Separate tables show net-flat groups, open/source-review groups and paired-trade detail. Aggregate differences have no pass/fail status or conditional tolerance. Detail differences above USD 1 have an amber background.
- **Interaction:** table selections do not cross-filter other tables, cards or slicers; use the slicers for a consistent page population. Source completeness/cutoff warnings remain visible.

This design intentionally does not implement native realised USD P&L, INR cash-flow conversion, transfer-P&L explanations, the proposed one-sided-deal P&L slicer, new matching rules or production acceptance.

**Superseded on the page, 14 December 2026:** the notional visuals were removed by [2.6](#26-usd-pl-page---14-december-2026). The `FX Trade Reconciliation` USD columns and measures remain in the model, and [validate_usd_notional.dax](../query/validate_usd_notional.dax) still applies.

## 2.6 USD P&L page - 14 December 2026

Implements [Business 2.4](./Guidebook_Business.md#24-usd-pl-page-decision---14-december-2026). Page `inrPnlDev`, display name **P&L (USD)**.

- **Source:** existing `INR PnL Reconciliation` (risk center x maturity month) plus `QuantumFile`. No relationships added; measures filter `QuantumFile` by month and `Profit Risk Center`.
- **Measures (folder `USD P&L`):** `Quantum P&L USD`, `Atlas P&L USD`, `P&L Difference USD` (Atlas - Quantum), `Quantum YTD P&L USD` (reference), `P&L Basis`. Lineage in [Data Mapping 3.6](./Guidebook_Data_Mapping.md#36-usd-pl-measures---14-december-2026).
- **Basis label:** `MTM` when Quantum's discount factor is below 1; `Review - open after maturity` when a matured cell's existing `Position Status` is not `Closed`; `Review - no unique rate` when a month lacks a single Quantum rate (Atlas is then blank); otherwise `Realised`. Mixed totals show the review label first.
- **Layout:** the theme is unchanged. Month and Risk Center dropdowns; four cards (Quantum, Atlas, Difference, Quantum YTD reference); a Month → Risk Center matrix with subtotals. Review basis cells are amber; differences are red when negative and blue when positive. There is no aggregate pass/fail tolerance.
- **Scope:** page filter on `INR PnL Reconciliation[Month]` for 2026. Open months maturing in 2027 are outside the page. The `Month` column now displays `mmm yyyy`.

# 3. Recommended design

## 3.1 Source layer

1. Subject to the unresolved source decision, load the latest available daily Quantum P&L file from the approved shared folder.
2. Record file name, file timestamp, extraction timestamp, cutoff, and row count.
3. Load the approved Atlas FX source after its exact table/report and filters are confirmed.
4. Retain source fields before transformations for traceability.
5. Fail visibly for a missing, unreadable, or structurally changed file; do not silently substitute a stale file.

## 3.2 Standardization layer

Normalize only approved rules for company/platform, department, Sbox, alternate code, profit/risk center, instrument, currency pair, deal identifier, maturity/expiry, direction, quantity, amounts, status, sign, currency, precision, and unit. Retain original values when a transformation affects matching.

## 3.3 Matching layer

Use a two-stage design only after approval:

1. Trade-level matching by approved deal identifier where available, otherwise an approved composite key.
2. Rollover-only aggregation using agreed grouping and identification rules. Other expiry-month net-position analysis is a separate control, not an aggregate trade match.

Every record should receive one explicit outcome: matched, Atlas-only, Quantum-only, amount/quantity difference, mapping exception, duplicate/ambiguous key, cancellation residual, or source/freshness exception.

The latest [working direction](./Guidebook_Business.md#22-10-december-2026-questionnaire-direction) requires the October 2026 maturity cutoff, exact comparable lots for rollover matching and a 100-unit per-currency amount threshold. v0.2.0 uses a different tolerance and does not expose lots in its reconciliation table; neither the requested match behavior nor USD/MYR reconciliation is established by its existing output.

## 3.4 Proposed two-level control - 8 December 2026

**Historical proposal, not approved.** Based on the [8 December development rules](./Guidebook_Business.md#2-scope-and-users) and [test results](./Guidebook_Validation.md#110-workbook-based-trade-and-pl-tests---8-december-2026). Conflicting directions were superseded by the [9 December clarification](./Guidebook_Business.md#21-9-december-2026-clarification) and [10 December questionnaire direction](./Guidebook_Business.md#22-10-december-2026-questionnaire-direction):

1. **Headline control:** realised P&L by Profit/Risk Center and maturity month, January-November 2026, comparing Atlas Σ signed `ConValue` with Quantum realised INR P&L. Requires Atlas-only `SWPINTPL` sweeps to be excluded or reported separately, while inter-platform hedge transfers (also `SWPINTPL`) are included, pending the SME.
2. **Drill-down:** trade-level matching on risk center, trade date, maturity month, rate and signed INR, using the tiers below. It explains headline residuals; it is not the control on its own.

| Tier | Rule | Comment shown |
| --- | --- | --- |
| Matched | All attributes equal | None |
| Matched with comment | Maturity date differs within the same month | Maturity date difference |
| Matched with comment | Small INR difference, all other attributes equal | INR rounding difference |
| Matched with comment | Summed amount of several trades at the same rate | Aggregated match |
| Not matched, flagged | Trade date differs | Trade date difference |
| Unresolved | Sweeps, month-end close-outs, cancellations | Awaiting SME rule |
| Unmatched | No candidate | Atlas-only or Quantum-only |

**Model gaps before v0.2.0:** the 0.1.0 `INR Reconciliation` treated all `SWPINTPL` like trades and keyed on prompt month without trade date or tiers. It had no realised P&L table. Version 0.2.0 closes these gaps ([section 2.1](#21-inr-reconciliation-v020---8-december-2026)). **Remaining gap:** the SharePoint Quantum file has no CTS, status or ticket column, so CTS deals cannot be excluded and `SGP…` close-outs cannot be identified.

# 4. Minimum Power BI outputs

1. **Control summary:** counts, matched/unmatched totals, quantities/amounts, source dates, and refresh status.
2. **Trade exception table:** source identifiers, mappings, instrument, currency pair, maturity, direction, amounts, difference, and exception category.
3. **Expiry-month net-position view:** Atlas and Quantum long/short/net positions and cancellation residual.
4. **Mapping-quality view:** missing, ambiguous, duplicate, and one-to-many mappings.
5. **Freshness and lineage view:** file timestamp, Atlas timestamp, refresh timestamp, and stale/missing source alert.
6. **Audit view:** rule version, approved tolerances, acceptance owner/date, exception owner, status, and remediation notes.

**10 December requested output, not implemented:** provide separately reviewed trade-matching and settled-P&L outputs, an open-position view, and a one-sided-deal slicer selecting Atlas-only, Quantum-only, or both without removing matched deals. Show close-out and transfer effects separately, prevent double counting, and expose exception comments, owner/status and reviewer with month-end Excel evidence. Apply the [working treatment and limits](./Guidebook_Business.md#22-10-december-2026-questionnaire-direction); specify the slicer's default and acceptance semantics before implementation.

