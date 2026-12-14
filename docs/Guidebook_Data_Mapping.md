# India Atlas V1-Quantum FX Reconciliation - Data Mapping

# Table of Contents

- [1. Source inventory](#1-source-inventory)
- [2. Business mapping baseline](#2-business-mapping-baseline)
- [3. Current model fields](#3-current-model-fields)
  - [3.1 Identifier lineage - 8 December 2026](#31-identifier-lineage---8-december-2026)
  - [3.2 INR reconciliation fields v0.2.0 - 8 December 2026](#32-inr-reconciliation-fields-v020---8-december-2026)
  - [3.3 Dept 122 loaded-model observation - 10 December 2026](#33-dept-122-loaded-model-observation---10-december-2026)
  - [3.4 Multi-currency development fields v0.3.0 - 10 December 2026](#34-multi-currency-development-fields-v030---10-december-2026)
  - [3.5 USD notional review - 14 December 2026](#35-usd-notional-review---14-december-2026)
  - [3.6 USD P&L measures - 14 December 2026](#36-usd-pl-measures---14-december-2026)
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
| [`Internal FX File 16 OCT. 2026.xlsx`](../Internal%20FX%20File%2016%20OCT.%202026.xlsx) | Treasury internal FX register; reference only, not loaded ([decision](./Guidebook_Business.md#2-scope-and-users)). Identifier lineage is in [section 3.1](#31-identifier-lineage---8-december-2026) |
| [`PF wise -YTD PNL Data - SEP'26.xlsx`](../PF%20wise%20-YTD%20PNL%20Data%20-%20SEP%2726.xlsx) | Quantum One PNL extract with `Finance PF View` and `Commercial PF View` pivots; reference only, not loaded |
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
| Booking or trade identification | `Deal No` | None; see [identifier lineage](#31-identifier-lineage---8-december-2026) | Confirmed: no shared identifier in Atlas |
| Trade date | `Deal_Date` | `Trade Date` | Candidate; verify date basis |
| Maturity | `MATURITY_Date` | `Expiry Date`, `Prompt Month` | Candidate; exact date versus month and lifecycle rules require approval |
| Business mapping | `Profit Risk Center`, `SBOX` | `Company`, `Dept`, `Profit/Risk Center` | Candidate; validate department mapping and missing values |
| Position | `Currency Pair`, `Currency`, `BuySell`, `FV1&FV2` | `Ccy`, `Buy/Sell`, `Lots`, `ConValue` | Candidate; validate grain, currency, sign and units |
| Rate | `contract_rate` | `Price` | Candidate; validate rate basis and precision |
| P&L | `Realized PnL at maturity in INR` (PNL workbook only) | Σ `ConValue` (sell positive, buy negative) by risk center and expiry month | Probable for realised P&L only; Atlas has no market rate for open MTM. See [validation](./Guidebook_Validation.md#110-workbook-based-trade-and-pl-tests---8-december-2026) |

**Development comparison key:** `allfut[Sign-adjusted Compound Key]` combines the existing risk center, exact expiry date, adjusted `ConValue` and `Price`, using three amount decimals and five rate decimals. It reverses `ConValue` for `S` and retains it for `B`; missing required inputs or unsupported directions produce a blank key for review. Compare with `QuantumFile[Compound key]` only as a candidate, not an approved trade match. The original Atlas key is unchanged. See [validation](./Guidebook_Validation.md#17-sign-adjusted-comparison-key---3-december-2026).

**Confirmed workbook example, not an Atlas match:** the [internal FX workbook](../Internal%20FX%20File%2016%20OCT.%202026.xlsx), `Internal FX MYR USD` row 82, lists Quantum booking `10020413`. The [September P&L workbook](../PF%20wise%20-YTD%20PNL%20Data%20-%20SEP%2726.xlsx), `One PNL Report` rows 136-137, has MYR and USD legs for that deal, with matching trade date, maturity and contract rate. The example uses corporate risk center `3170002300`, not a confirmed in-scope India platform. It supports a candidate workbook-to-workbook booking link, not full source equivalence or an Atlas match.

The earlier model uses:

- Atlas `Dept`, `Deal No.`, `Dealt Ccy`, `Settle Ccy`, `Trade Date`, `Maturity Date`, `Dealt Amount`, `Settle Amount`, `Traded ROE`, and `B/S`.
- Quantum `Deal No`, `SBOX`, `Entity`, `Instrument`, `BuySell`, `Currency Pair`, `Deal_Date`, `MATURITY_Date`, `contract_rate`, `Currency`, `Profit/Risk Center`, and derived amounts.

These are candidate field alignments, not an approved data contract.

## 3.1 Identifier lineage - 8 December 2026

Values, not column names, were compared across the workbooks and the live `allfut` table. A link counted only when trade date, rate and amount also agreed. See [validation](./Guidebook_Validation.md#110-workbook-based-trade-and-pl-tests---8-december-2026).

| Internal FX `Internal ` column | Example | Links to | Agreement | Status |
| --- | --- | --- | ---: | --- |
| C `Deal no.` | `3180/2026` | Nothing. Numbers coincide with Atlas `Serial No.`/`Unique` but never agree on date, rate or amount | 0% | Confirmed not a link |
| T (unlabelled) | `21394` | Quantum `Ticket Number` | 95% | Probable |
| U `Quantum Booking No.` | `11181958` | Quantum `Deal No`; 30 `#N/A` and 6 pasted amounts | 90% | Probable |
| B `TT Details` | Free text | Partly Quantum `Ticket Number` | 71% | Unreliable |

- **Confirmed:** no Atlas `allfut` column carries a Quantum or internal FX reference. Atlas-to-Quantum matching must use attributes: Profit/Risk Center, trade date, maturity, rate and signed amount.
- When T and the booking number disagree, either can be the correct one; neither is a complete key.
- **Probable:** Atlas `Expiry Date` is the maturity field. For 510 of 545 register rows that exactly match Atlas on trade date, rate and INR, it equals the register `Value Date`.
- **Observed sign mapping:** Atlas `S` maps to −`ConValue` and `B` to +`ConValue`, which equals the Quantum INR leg `FV1&FV2`. Atlas `Lots` is the USD notional.
- Quantum `Ticket Number` patterns: 5-digit treasury tickets, `SGP…` month-end close-outs, and text such as `FWDUSDINR-3963-2026/03/10`.
- The PNL workbook's `CTS Deal` flag identifies FX Swap OnShore near legs with same-day maturity. The SharePoint Quantum file loaded by the model has no `Ticket Number`, status or CTS column, so the CTS exclusion and close-out identification cannot yet be applied from the model source.

## 3.2 INR reconciliation fields v0.2.0 - 8 December 2026

Fields used by the [v0.2.0 design](./Guidebook_Design.md#21-inr-reconciliation-v020---8-december-2026). These are development mappings, not approved rules.

| Model field | Atlas source (`allfut`) | Quantum source (`QuantumFile`) |
| --- | --- | --- |
| `Risk Center` | `Profit/Risk Center` | `Profit Risk Center` |
| `Month` | Start of `Prompt Month` | Start of `MATURITY_Date` month |
| Trade date (key) | `Trade Date` | `Deal_Date` |
| Rate (key, 4 dp) | `Price` | `contract_rate` |
| Signed INR | `B` +`ConValue`, `S` −`ConValue` | INR leg `FV1&FV2` |
| Identifier | `Serial No.` / `Unique` | `Deal No` |
| `Flow Type` | `Memo` text, plus instrument `SWPINTPL` | Constant `Quantum deal` |
| P&L USD net | −Signed INR ÷ `Price` (`NSEFX` only) | −INR ÷ `contract_rate` |

## 3.3 Dept 122 loaded-model observation - 10 December 2026

The loaded `India_Atlas_V1_Quantum_Recon_Semantic` model stores Dept 122 as the zero-padded string `0122`. A read-only live `pbi` query found these company-specific lookup rows:

| Company | Dept | Loaded description | Category | AltCode | Sbox | Profit/Risk Center | CompanyDeptKey |
| --- | --- | --- | --- | --- | --- | ---: | --- |
| IG | `0122` | `B0173 - Cash-Ccy - Yellow Peas` | `01` | `S017301` | `B0173` | `2010004900` | `IG|0122` |
| PG | `0122` | `B2375 - Cash-Ccy - Yellow Peas` | `01` | `S237501` | `B2375` | `2010004900` | `PG|0122` |

`allfut` contains only the IG row for `0122`: 327 loaded INR rows at `2010004900` (55 `NSEFX`, 272 `SWPINTPL`). PG is not in the `allfut` population. No I6 `0122` lookup row appeared in this snapshot. The lookup derives the center through company and category; the Atlas relationship uses the full company-department key, so department number alone is not a unique key.

Quantum contains 18 loaded USD/INR legs (9 deals, one USD and one INR leg per deal) at `2010004900`, under `IN02-GRAINS`. The center is present once in `DimRiskCenter`. Filtering `cmy102_dept` to IG/`0122` left all 2,212 Quantum rows visible; use the shared risk-center dimension for cross-system filtering. That shared center does not establish a trade-level link or justify allocating Quantum rows between departments.

The user confirmed on 10 December 2026 that the profit center is correct. The loaded lookup description is Cash Yellow Peas, while the 16 April business mapping baseline labels IG/122 as Grain Other Feed Grains. Preserve both source descriptions; do not infer current open-position status or resolve historical I6/LDCINOIL references from this snapshot. Reproducible query and scope details are in [validation 1.13](./Guidebook_Validation.md#113-dept-122-loaded-model-mapping---10-december-2026).

## 3.4 Multi-currency development fields v0.3.0 - 10 December 2026

These are development mappings, not finance-approved lineage. The [review table](../India_Atlas_V1_Quantum_Recon_Semantic.SemanticModel/definition/tables/FX%20Trade%20Reconciliation.tmdl) retains source identifiers and values alongside candidate outcomes.

| Review field | Atlas `allfut` | Quantum `QuantumFile` |
| --- | --- | --- |
| Center and month | `Profit/Risk Center`, `Prompt Month` | `Profit Risk Center`, `MATURITY_Date` |
| Identifier and dates | `Company`, `Serial No.`, `Unique`, `Trade Date`, `Expiry Date` | `Deal No`, `Deal_Date`, `MATURITY_Date` |
| Compared currency and amount | INR `NSEFX`/`SWPINTPL` or MYR `NSEMYR`; `B` +`ConValue`, `S` -`ConValue` | INR for USD/INR or MYR for USD/MYR, `FV1&FV2` |
| Rate and lots | `Price`, `Lots` | `contract_rate`, `Number of Lots`, `Open Lot` |
| Other currency leg | `Lots` is shown separately; equivalence is unresolved | Other leg currency and `FV1&FV2`, when unique; supported candidates require a consistent USD leg |
| Review labels | `Memo` and `Instrument`, heuristically classified | Pair, currency, identifiers and leg consistency |

USD/MYR sign and `ConValue` meaning remain an explicitly flagged development candidate. Unsupported Quantum pairs are displayed by currency leg for review, not matched. Missing compared legs and missing months are retained for review. Original source precision, lot equivalence and pair coverage are not established.

## 3.5 USD notional review - 14 December 2026

**Confirmed in the loaded Desktop model and local definitions; development use approved by Bee Kian Ong on 14 December 2026.** Applies only to USD/INR; not P&L, settlement proof, a currency conversion, or approval of comparable rollover lots.

| Review field | Lineage and treatment |
| --- | --- |
| `Atlas Lots` | Direct `allfut[Lots]`, an unsigned USD principal in the checked population. It is not a number of standard contract lots and is not P&L. |
| `Atlas USD Signed` | Source `Buy/Sell`: Buy = negative lots (USD paid), Sell = positive lots (USD received). Use direction directly, including zero-INR-value trades; do not infer direction from INR amount. Preserve raw lots separately. |
| `Quantum Other Amount` | `QuantumFile[FV1&FV2]` from the unique other-currency row with the same deal, pair and risk center. The existing other-leg status also verifies currency USD, rate, trade date and maturity consistency. |
| `Quantum USD Signed` | The other amount only when currency is USD and other-leg status is `One other leg`; retain a standalone selected USD row's own amount when the compared INR leg is absent. Missing/ambiguous inputs remain blank and are counted for review, not replaced with zero. |
| `USD Pair Difference` | Signed Atlas USD minus signed Quantum USD, only for existing paired candidates with both inputs. |
| `USD Pair Check` | Inclusive absolute USD 1 check on existing paired candidates; explicit missing-input and not-paired labels. No aggregate pass/fail tolerance. |
| `USD Maturity Month` | `FX Trade Reconciliation[Month]`, displayed as `yyyy-MM`; inherited Atlas prompt month or Quantum maturity month. |
| `USD Position Group` | Complete source USD positions by risk center and maturity month, including `NSEFX` and `SWPINTPL` INR Atlas rows and USD/INR Quantum USD legs. Both nonempty sources must net to USD 0.00 at cents precision to be net-flat. Missing inputs/sources are review groups; nonzero positions are open/review. |

**Observed valuation distinction:** Quantum `Realized PnL at maturity in USD` contains converted cash flows on both legs. October and November INR-leg values reconcile to `FV1&FV2 / FX_Factor_Maturity`, using respectively 94.9496 and 92.3253 in this snapshot. Those rates are not used in the approved notional page. A USD leg alone can net to zero while both converted legs have nonzero realised USD.

## 3.6 USD P&L measures - 14 December 2026

**Observed for Quantum; Atlas rule approved for development only (Bee Kian Ong, 14 December 2026).** USD/INR, by `INR PnL Reconciliation` risk center and maturity month.

| Measure | Lineage and treatment |
| --- | --- |
| `Quantum P&L USD` | Σ `QuantumFile` USD/INR rows: USD leg `FV1&FV2` + INR leg `FV1&FV2 / FX_Fwd_Factor`, × `Discount Factor`. Reproduces `Realized PnL at maturity in USD` for matured months and `Today MTM` for open months. |
| `Atlas P&L USD` | `(Atlas USD Net + Atlas Realised INR / F) × DF`, where F and DF are Quantum's single `FX_Fwd_Factor` and `Discount Factor` for that month's INR legs. Atlas inputs are the existing NSEFX values. Blank if the month has no single rate. |
| `P&L Difference USD` | Atlas − Quantum. |
| `Quantum YTD P&L USD` | Σ `QuantumFile[YTD PnL (USD)]`; this counts only the 2026 portion of P&L, so there is no Atlas equivalent. |
| `P&L Basis` | Realised / MTM / review label; see [Design 2.6](./Guidebook_Design.md#26-usd-pl-page---14-december-2026). |

**Limit:** because Atlas uses Quantum's rates, the comparison detects position and cash-flow differences but not rate-source differences. Quantum's valuation date is not recorded in the file.

# 4. Mapping controls and gaps

- Preserve one-to-many instrument mappings; do not collapse them without an approved normalization rule.
- Treat missing or ambiguous profit/risk centers as mapping exceptions, not automatic unmatched trades.
- The user's current direction is to follow the PBIP `cmy102_dept` lookup and disregard the old mapping. The loaded center for IG/`0122` is `2010004900` and the user confirmed it is correct; the lookup alone does not establish company scope or current status/activity. Retain the historical label discrepancy as evidence; confirm applicable company and status with Anamika/Arun.
- Do not infer a unique cross-system trade key from the mapping.
- Confirm whether `NSEFX / SWPINTPL` means a combined category or multiple permitted instruments.
- Test each candidate key for uniqueness, completeness, stability, and cross-system availability.
- Deal rows are currency legs in the inspected snapshot; retain currency when matching or aggregating. See the [dated validation](./Guidebook_Validation.md).
- The [latest 10 December clarification](./Guidebook_Business.md#22-10-december-2026-questionnaire-direction) requires exact lot comparison for rollover matching. Establish the comparable Quantum leg, Atlas lot units, signs and currency-pair basis before implementing or claiming this match rule; do not infer them from the 100-unit amount threshold.
- `QuantumFile[Number of Lots]` and `QuantumFile[Open Lot]` were restored and refreshed on 10 December, but both were zero for all 460 retained October-onward USD/INR and USD/MYR legs. They are not established as comparable to Atlas `Lots`; see [validation 1.14](./Guidebook_Validation.md#114-quantum-lot-fields---10-december-2026).

