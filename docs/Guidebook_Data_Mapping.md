# India Atlas V1-Quantum FX Reconciliation - Data Mapping

# Table of Contents

- [1. Source inventory](#1-source-inventory)
- [2. Business mapping baseline](#2-business-mapping-baseline)
- [3. Current model fields](#3-current-model-fields)
- [4. Mapping controls and gaps](#4-mapping-controls-and-gaps)

**Working baseline:** [Guidebook index](./India_Atlas_V1_Quantum_FX_Recon_Guidebook.md). Mappings below are observed or proposed unless explicitly marked confirmed.

# 1. Source inventory

| Artifact | Observed use |
| --- | --- |
| [`Atlas vs Quantum Reconciliation - Atlas v1.pbip`](../Atlas%20vs%20Quantum%20Reconciliation%20-%20Atlas%20v1.pbip) | Earlier Atlas V1-Quantum PBIP project |
| [`India_Atlas_V1_Quantum_Recon_Semantic.pbip`](../India_Atlas_V1_Quantum_Recon_Semantic.pbip) | Separate India semantic PBIP project |
| [`Atlas V1.tmdl`](../Atlas%20vs%20Quantum%20Reconciliation%20-%20Atlas%20v1.SemanticModel/definition/tables/Atlas%20V1.tmdl) | Current Atlas partition and derived key logic |
| [`Quantum PNL.tmdl`](../Atlas%20vs%20Quantum%20Reconciliation%20-%20Atlas%20v1.SemanticModel/definition/tables/Quantum%20PNL.tmdl) | Current Quantum partition and derived key logic |
| [`allfut.tmdl`](../India_Atlas_V1_Quantum_Recon_Semantic.SemanticModel/definition/tables/allfut.tmdl) | Candidate Atlas futures data fields |
| [`QuantumFile.tmdl`](../India_Atlas_V1_Quantum_Recon_Semantic.SemanticModel/definition/tables/QuantumFile.tmdl) | Candidate Quantum file fields |
| [`Internal FX File 16 OCT. 2026.xlsx`](../Internal%20FX%20File%2016%20OCT.%202026.xlsx) | Supplied internal FX workbook; lineage to Asia Daily P&L unresolved |
| [`PF wise -YTD PNL Data - SEP'26.xlsx`](../PF%20wise%20-YTD%20PNL%20Data%20-%20SEP%2726.xlsx) | Supplied YTD P&L workbook |
| [`AtlasV1.xlsx`](../AtlasV1.xlsx) | Supplied Atlas workbook |
| [`schemaV1_table_column.sql`](../query/schemaV1_table_column.sql) | Atlas schema discovery query |
| [`i6_table_column.xlsx`](../result/i6_table_column.xlsx) | Atlas schema discovery output |
| [`atlas-v1-field-mapping.txt`](../ignore/atlas-v1-field-mapping.txt) | Field-mapping guidance and evidence sources |

# 2. Business mapping baseline

The following mapping was supplied by Arun on 16 April 2026. Confidence is **Medium**: the business values are evidenced, but technical lineage to database columns and Quantum metadata is not validated.

| Company / platform | Dept | Sbox | Alternate code | Quantum profit/risk center | Atlas instrument | Currency pair |
| --- | ---: | --- | --- | ---: | --- | --- |
| I6 / Oilseeds | 1501 | B0815 - SOYAOIL CASH | S081501 | 2210008700 | NSEFX; SWPINTPL | USD/INR |
| I6 / Oilseeds | 1601 | B0816 - PALM OIL CASH | S081601 | 2210008900 | NSEMYR | USD/MYR |
| IR / Rice | 503 | B1378 | S137801 | 2510004600 | NSEFX; SWPINTPL | USD/INR |
| IG / Pulses | 126 | B4763 | S476301 | 1710000200 | NSEFX; SWPINTPL | USD/INR |
| IG / Grain Wheat | 205 | B0334 | S033401 | 2010004100 | NSEFX; SWPINTPL | USD/INR |
| IG / Grain Other Feed Grains | 122 | B0173 | S017301 | 2010004900 | NSEFX; SWPINTPL | USD/INR |
| IG / Corn | 405 | B4784 | S478401 | 2010006800 | NSEFX; SWPINTPL | USD/INR |

# 3. Current model fields

**User-confirmed company/counterparty scope, 3 December 2026:** IS corresponds to `IN02-SUGAR`; the user supplied J3 as `IN02-FFS`. Both are now permitted by the source queries. This is a company-level scope mapping only, not validation of a department, risk center, trade identifier, sign or amount rule. See the [scope decision](./Guidebook_Business.md#2-scope-and-users). Nine J3 lookup rows were subsequently observed in the loaded model; see [validation](./Guidebook_Validation.md#16-department-and-risk-center-relationships---3-december-2026).

The newer semantic model contains candidate Atlas fields including `Company`, `Trade Date`, `Buy/Sell`, `Lots`, `Instrument`, `Prompt Month`, `Dept`, `Ccy`, `Expiry Date`, and amounts. Its `QuantumFile` table contains candidate fields including `Deal No`, `SBOX`, `Entity`, `Instrument`, `BuySell`, `Currency Pair`, `Deal_Date`, `MATURITY_Date`, `Currency`, `FV1&FV2`, `contract_rate`, `Profit Risk Center`, and P&L values.

| Candidate use | QuantumFile field | Candidate Atlas `allfut` field | Status |
| --- | --- | --- | --- |
| Booking or trade identification | `Deal No` | No verified equivalent | Unresolved; do not assume identifiers match |
| Trade date | `Deal_Date` | `Trade Date` | Candidate; verify date basis |
| Maturity | `MATURITY_Date` | `Expiry Date`, `Prompt Month` | Candidate; exact date versus month and lifecycle rules require approval |
| Business mapping | `Profit Risk Center`, `SBOX` | `Company`, `Dept`, `Profit/Risk Center` | Candidate; validate department mapping and missing values |
| Position | `Currency Pair`, `Currency`, `BuySell`, `FV1&FV2` | `Ccy`, `Buy/Sell`, `Lots`, `ConValue` | Candidate; validate grain, currency, sign and units |
| Rate | `contract_rate` | `Price` | Candidate; validate rate basis and precision |
| P&L | MTM, realized and YTD P&L fields | No verified equivalent | Investigative only; do not calculate differences without an agreed basis |

**Development comparison key:** `allfut[Sign-adjusted Compound Key]` combines the existing risk center, exact expiry date, adjusted `ConValue` and `Price`, using three amount decimals and five rate decimals. It reverses `ConValue` for `S` and retains it for `B`; missing required inputs or unsupported directions produce a blank key for review. Compare with `QuantumFile[Compound key]` only as a candidate, not an approved trade match. The original Atlas key is unchanged. See [validation](./Guidebook_Validation.md#17-sign-adjusted-comparison-key---3-december-2026).

**Confirmed workbook example, not an Atlas match:** the [internal FX workbook](../Internal%20FX%20File%2016%20OCT.%202026.xlsx), `Internal FX MYR USD` row 82, lists Quantum booking `10020413`. The [September P&L workbook](../PF%20wise%20-YTD%20PNL%20Data%20-%20SEP%2726.xlsx), `One PNL Report` rows 136-137, has MYR and USD legs for that deal, with matching trade date, maturity and contract rate. The example uses corporate risk center `3170002300`, not a confirmed in-scope India platform. It supports a candidate workbook-to-workbook booking link, not full source equivalence or an Atlas match.

The earlier model uses:

- Atlas `Dept`, `Deal No.`, `Dealt Ccy`, `Settle Ccy`, `Trade Date`, `Maturity Date`, `Dealt Amount`, `Settle Amount`, `Traded ROE`, and `B/S`.
- Quantum `Deal No`, `SBOX`, `Entity`, `Instrument`, `BuySell`, `Currency Pair`, `Deal_Date`, `MATURITY_Date`, `contract_rate`, `Currency`, `Profit/Risk Center`, and derived amounts.

These are candidate field alignments, not an approved data contract.

# 4. Mapping controls and gaps

- Preserve one-to-many instrument mappings; do not collapse them without an approved normalization rule.
- Treat missing or ambiguous profit/risk centers as mapping exceptions, not automatic unmatched trades.
- Keep Dept 122 unresolved until Anamika/Arun confirm company, status, and activity.
- Do not infer a unique cross-system trade key from the mapping.
- Confirm whether `NSEFX / SWPINTPL` means a combined category or multiple permitted instruments.
- Test each candidate key for uniqueness, completeness, stability, and cross-system availability.
- Deal rows are currency legs in the inspected snapshot; retain currency when matching or aggregating. See the [dated validation](./Guidebook_Validation.md).

