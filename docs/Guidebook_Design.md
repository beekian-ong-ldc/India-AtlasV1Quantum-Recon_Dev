# India Atlas V1-Quantum FX Reconciliation - Design

# Table of Contents

- [1. Design status](#1-design-status)
- [2. Current PBIP findings](#2-current-pbip-findings)
- [3. Recommended design](#3-recommended-design)
- [4. Minimum Power BI outputs](#4-minimum-power-bi-outputs)

**Working baseline:** [Guidebook index](./India_Atlas_V1_Quantum_FX_Recon_Guidebook.md). This is a development design, not an approved rule set.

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
2. Expiry-month fallback aggregated by approved instrument, currency, expiry month, department/mapping, and direction for cancellation or offset residuals.

Every record should receive one explicit outcome: matched, Atlas-only, Quantum-only, amount/quantity difference, mapping exception, duplicate/ambiguous key, cancellation residual, or source/freshness exception.

# 4. Minimum Power BI outputs

1. **Control summary:** counts, matched/unmatched totals, quantities/amounts, source dates, and refresh status.
2. **Trade exception table:** source identifiers, mappings, instrument, currency pair, maturity, direction, amounts, difference, and exception category.
3. **Expiry-month net-position view:** Atlas and Quantum long/short/net positions and cancellation residual.
4. **Mapping-quality view:** missing, ambiguous, duplicate, and one-to-many mappings.
5. **Freshness and lineage view:** file timestamp, Atlas timestamp, refresh timestamp, and stale/missing source alert.
6. **Audit view:** rule version, approved tolerances, acceptance owner/date, exception owner, status, and remediation notes.

