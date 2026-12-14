# India Atlas V1-Quantum FX Reconciliation - Delivery and Validation

# Table of Contents

- [1. Daily and weekly runbook](#1-daily-and-weekly-runbook)
  - [1.1 Before refresh](#11-before-refresh)
  - [1.2 During refresh](#12-during-refresh)
  - [1.3 Review](#13-review)
  - [1.4 Close](#14-close)
- [2. Validation gates](#2-validation-gates)
  - [2.1 Source validation](#21-source-validation)
  - [2.2 Data validation](#22-data-validation)
  - [2.3 Reconciliation validation](#23-reconciliation-validation)
  - [2.4 Acceptance](#24-acceptance)
- [3. Action register](#3-action-register)
- [4. Stakeholder questionnaire](#4-stakeholder-questionnaire)
- [5. Guardrails](#5-guardrails)

**Working baseline:** [Guidebook index](./India_Atlas_V1_Quantum_FX_Recon_Guidebook.md). Production acceptance is not yet evidenced. Dated results are in the [validation guidebook](./Guidebook_Validation.md); the [source inventory](./Guidebook_Data_Mapping.md#1-source-inventory) is the source register.

**Development v0.3.0:** the new trade view is partial; settled P&L, its one-sided-deal slicer, rollover grouping, unsupported currency mappings and source/cutoff acceptance remain open. The visible legacy P&L is settlement-unverified. See [design 2.2](./Guidebook_Design.md#22-multi-currency-development-view-v030---10-december-2026) and [validation 1.15](./Guidebook_Validation.md#115-multi-currency-development-v030---10-december-2026).

**14 December update:** the user replaced the legacy P&L page with a 2026 YTD **USD notional comparison**, not an implementation of the outstanding settled-P&L control. USD 1 applies only to paired-trade checks; aggregate differences have no pass/fail tolerance. See [design 2.5](./Guidebook_Design.md#25-usd-notional-comparison---14-december-2026).

**14 December, later:** the notional page was replaced by **P&L (USD)**, with monthly Quantum and Atlas USD P&L (realised or MTM). Open items: finance acceptance of the Quantum-rate Atlas valuation; which Quantum basis is authoritative (realised/MTM or YTD); and the Atlas open positions after maturity in November (2210008700, USD 19.2M) and April. See [design 2.6](./Guidebook_Design.md#26-usd-pl-page---14-december-2026) and [validation 1.21](./Guidebook_Validation.md#121-usd-pl-page---14-december-2026).

# 1. Daily and weekly runbook

## 1.1 Before refresh

- Confirm the approved Quantum file is present and is the latest available file.
- Confirm the Atlas source is reachable and the expected schema is present.
- Record the source cutoff and report date.
- Verify current-month and forward maturity months are included.

## 1.2 During refresh

- Record source metadata and row counts.
- Apply only approved filters and mappings.
- Produce visible data-quality results for missing departments, profit/risk centers, dates, amounts, and keys.
- Stop or mark the refresh non-production when source structure or required mappings change.

## 1.3 Review

- Use `FX matched comparison` for existing exact/flagged pairs and `FX unmatched review` for all unpaired records, with Quantum above Atlas. `Counterpart suggested = True` narrows the latter; clear it to retain records without suggestions. Categories overlap, rate precision is assumed, and suggested counterparts are not matches. See the [controller page design](./Guidebook_Design.md#24-controller-comparison-pages---10-december-2026).
- Use `P&L (USD)` for monthly 2026 USD/INR P&L: Quantum and Atlas realised (matured) or MTM (open). Investigate amber `Review` rows first; expand a month to find the risk center. Quantum YTD P&L is reference only.
- Review Atlas and Quantum counts.
- Review matched, Atlas-only, Quantum-only, duplicate, mapping, and residual counts.
- Review exceptions by company, department, Sbox, instrument, currency pair, and maturity month.
- Escalate missing Atlas entries to the trader using the weekly process.
- For cancellations, review expiry-month net position rather than assuming trade-wise cancellation.
- For the proposed October-onward control, record the one-sided-deal selection and review settled P&L separately from open positions; see the [latest working direction](./Guidebook_Business.md#22-10-december-2026-questionnaire-direction).

## 1.4 Close

- Record reviewer, review date, source file date, report cutoff, rule version, and exception status.
- Preserve the report output or approved snapshot for audit evidence if the operational source retains latest-file-only data.
- Do not overwrite unresolved decisions with undocumented manual adjustments.

# 2. Validation gates

## 2.1 Source validation

- [ ] Exact Atlas source and population for I6, IG, IR, IS, and J3 validated.
- [ ] Quantum source-of-truth artifact documented and reconciled to any internal FX file.
- [ ] Source filters, cutoff dates, and refresh cadence approved.
- [ ] Latest-file-only behavior and audit snapshot approach documented.
- [ ] Latest-file selection tested when more than ten SharePoint items match.
- [ ] A common Atlas and Quantum as-of cutoff and source timestamps approved.

## 2.2 Data validation

- [ ] Row counts and date ranges checked for both sources.
- [ ] Required fields are populated or explicitly classified as mapping exceptions.
- [ ] Department and profit/risk-center mappings are complete enough for the approved scope.
- [ ] Key uniqueness and duplicate behavior are tested.
- [ ] Sign, currency, unit, and rounding rules are approved and tested.

## 2.3 Reconciliation validation

- [ ] Approved population is implemented without hidden filters.
- [ ] Trade-level and expiry-month fallback results are independently reviewed.
- [ ] Cancellation examples supplied by the business pass expected outcomes.
- [ ] Tolerances/materiality are applied consistently.
- [ ] Exact rollover lot units and mapping, the 100-unit boundary and flags, and the one-sided-deal slicer are tested against the latest working direction.
- [ ] Transfer and close-out effects are separately traceable without double counting; open-position residuals are not presented as settled P&L.
- [ ] Exception categories are understandable to Finance and traders.

## 2.4 Acceptance

- [ ] Arun, Anamika, and Ravneet, or their nominated approver, have signed off the population and logic.
- [ ] Finance control owner has approved tolerances/materiality.
- [ ] Source owners and exception owners are documented.
- [ ] Refresh failure behavior has been tested.
- [ ] Production acceptance date and rule version are recorded.

# 3. Action register

| Action | Owner(s) | Exit evidence |
| --- | --- | --- |
| Identify correct Atlas futures/options source | Bee with Keyu and Atlas SMEs | Exact table/report, filters, sample rows, current date coverage |
| Confirm Quantum source of truth | Manish, Ramesh, Anamika, Arun | Written source decision and equivalence test |
| Confirm October-onward population and control outputs | India Platform Controlling | Production-approved open-and-settled population, separate control outputs, cutoff and open-month treatment; see [working direction](./Guidebook_Business.md#22-10-december-2026-questionnaire-direction) |
| Complete profit/risk-center mapping | Abhishek with Manish / Platform Controlling | Approved mapping and missing-value treatment |
| Investigate unmatched Atlas department mappings | BI and Platform Controlling | Review 554 loaded I6/IG rows without a department lookup match and recheck after refresh; see [validation](./Guidebook_Validation.md#16-department-and-risk-center-relationships---3-december-2026) |
| Validate added IS/J3 population after refresh | BI and Platform Controlling | IS/J3 and sugar/FFS rows loaded; J3 department/risk-center gaps reviewed; see [scope validation](./Guidebook_Validation.md#15-is-and-j3-inclusion---3-december-2026) |
| Confirm Dept 122 | Anamika / Arun | Confirm company, status/activity, and business label against the loaded IG/PG `0122` Cash Yellow Peas rows; center `2010004900` is user-confirmed. See [mapping 3.3](./Guidebook_Data_Mapping.md#33-dept-122-loaded-model-observation---10-december-2026) and [validation 1.13](./Guidebook_Validation.md#113-dept-122-loaded-model-mapping---10-december-2026) |
| Define matching and cancellation aggregation | Platform Controlling + BI | Key specification and tested examples |
| Validate development sign-adjusted candidates | Platform Controlling + BI | Confirm sell-sign interpretation with worked trades; review trade-date differences and decide how the comparison key will feed a matching output; see [validation](./Guidebook_Validation.md#17-sign-adjusted-comparison-key---3-december-2026) |
| Define tolerances/materiality | Finance control owner | Signed tolerance matrix |
| Validate latest daily Quantum ingestion | Bee | Successful refresh evidence and source metadata |
| Review duplicate leg keys | BI/model owner to be confirmed | Reviewed duplicate-key handling; the broken `FinalKey` table was removed on 10 December, not repaired. See [validation 1.16](./Guidebook_Validation.md#116-hidden-page-and-table-cleanup---10-december-2026) |
| Obtain a worked Atlas-to-Quantum example and common cutoff | India Platform Controlling and source owners | Sample identifiers, expected result and agreed as-of basis |
| Obtain final acceptance | Named business approver(s) | Sign-off record and production date |
| Confirm lifecycle P&L treatment | Anamika and relevant counterparty controllers | Approved sweep/close-out P&L treatment and expected-sweep exceptions; no Quantum match is required for sweeps |
| Validate in-scope transfer effects | Platform Controlling | Source-backed October-onward examples, realised effect and no double counting; pre-October workbook results remain historical ([validation](./Guidebook_Validation.md#110-workbook-based-trade-and-pl-tests---8-december-2026)) |
| Review in-scope risk-center reallocations | Platform Controlling | Flag different-centre counterparts without cross-centre matching; document ownership and source corrections for October-onward exceptions |
| Validate October-onward daily Quantum coverage and cutoff | Bee with Ramesh | Confirmed daily file identity, maturity coverage and common Atlas/Quantum cutoff; do not require CTS or ticket fields absent from that source |
| Validate matching limits and P&L materiality | Finance control owner and BI | Test exact rollover lots and the inclusive 100-unit amount rule across currencies; separately obtain production acceptance of the proposed ₹0 monthly unexplained P&L materiality |
| Establish comparable Quantum FX lots | BI and Quantum source owner | Explain the zero values in both restored lot fields and validate the source, sign and units against Atlas `Lots`; see [validation 1.14](./Guidebook_Validation.md#114-quantum-lot-fields---10-december-2026) |
| Confirm latest reconciliation guidance | Anamika and relevant counterparty controllers | Confirm control population, open-month presentation, P&L treatment, exception review and sign-off. See the [10 December direction](./Guidebook_Business.md#22-10-december-2026-questionnaire-direction) and [question list](./Questions_for_Anamika_2026-12-08.md) |
| Validate precision and close-match rules | Finance control owner and BI | Resolve stored precision, comparison order, rate boundaries and ambiguous candidates; test the 100-unit amount rule on October-onward pairs |
| Confirm daily Quantum fields and source | Quantum source owner | Identify the authoritative daily file and inspect its fields; do not add CTS/ticket fields from a reference workbook or apply case rules. See [historical check](./Guidebook_Validation.md#112-historical-cts-and-ticket-check---9-december-2026) |
| Validate rollover labels | Platform Controlling and BI | Check memo-based candidates against confirmed rollovers, including missing or ambiguous memos, and approve aggregation keys |
| Confirm cancellation examples and expected results | Anamika and relevant counterparty controllers | Worked expiry-month net-position examples, including remaining long/short positions |
| Specify and validate one-sided-deal slicer | BI and Finance Control | Atlas-only, Quantum-only and both selections affect one-sided deals without removing matched deals; validate default, settled-P&L impact and transfer/close-out non-duplication |
| Review in-scope v0.2.0 exceptions | Platform Controlling | Re-filter the historical development output to October-onward maturity and review relevant trade-date differences and one-sided rows; do not treat the original all-period counts as the current population |
| Review PBIP and live-model metadata divergence | BI/model owner | Resolve the 14-table metadata divergence; the first page with unresolved field references was removed. See [validation 1.16](./Guidebook_Validation.md#116-hidden-page-and-table-cleanup---10-december-2026) |

# 4. Stakeholder questionnaire

Use the [Questions for Anamika](./Questions_for_Anamika_2026-12-08.md) as the current stakeholder question list. It includes the 10 December working directions and user-reported guidance; production acceptance remains outstanding.

# 5. Guardrails

- Never request, store, or document credentials or secret-bearing connection strings.
- Do not infer that no Atlas records means no India FX activity.
- Do not treat Asia Daily P&L and the Internal FX file as equivalent without lineage evidence.
- Do not load the internal FX or YTD P&L workbooks into the model; they are reference only.
- Do not use internal FX register booking numbers as a match key; they contain keying errors (see [identifier lineage](./Guidebook_Data_Mapping.md#31-identifier-lineage---8-december-2026)).
- Do not silently substitute open-only or YTD scope for the October-onward open-and-settled working population.
- Do not infer a trade key from similarly named fields.
- Treat missing mappings and source freshness failures as visible exceptions.
- Keep TERM out of this workstream unless a separately approved scope change is made.
- Remote SQL is read-only and requires prior confirmation of server, database, schema/object, filters, and sampling or profiling scope.

