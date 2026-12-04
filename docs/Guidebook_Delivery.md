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

- Review Atlas and Quantum counts.
- Review matched, Atlas-only, Quantum-only, duplicate, mapping, and residual counts.
- Review exceptions by company, department, Sbox, instrument, currency pair, and maturity month.
- Escalate missing Atlas entries to the trader using the weekly process.
- For cancellations, review expiry-month net position rather than assuming trade-wise cancellation.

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
| Finalize open-only versus YTD scope | India Platform Controlling | Approved population statement |
| Complete profit/risk-center mapping | Abhishek with Manish / Platform Controlling | Approved mapping and missing-value treatment |
| Investigate unmatched Atlas department mappings | BI and Platform Controlling | Review 554 loaded I6/IG rows without a department lookup match and recheck after refresh; see [validation](./Guidebook_Validation.md#16-department-and-risk-center-relationships---3-december-2026) |
| Validate added IS/J3 population after refresh | BI and Platform Controlling | IS/J3 and sugar/FFS rows loaded; J3 department/risk-center gaps reviewed; see [scope validation](./Guidebook_Validation.md#15-is-and-j3-inclusion---3-december-2026) |
| Confirm Dept 122 | Anamika / Arun | Company, status, and activity decision |
| Define matching and cancellation aggregation | Platform Controlling + BI | Key specification and tested examples |
| Validate development sign-adjusted candidates | Platform Controlling + BI | Confirm sell-sign interpretation with worked trades; review trade-date differences and decide how the comparison key will feed a matching output; see [validation](./Guidebook_Validation.md#17-sign-adjusted-comparison-key---3-december-2026) |
| Define tolerances/materiality | Finance control owner | Signed tolerance matrix |
| Validate latest daily Quantum ingestion | Bee | Successful refresh evidence and source metadata |
| Resolve newer model `FinalKey` error and duplicate leg keys | BI/model owner to be confirmed | Working definition and reviewed duplicate-key handling |
| Obtain a worked Atlas-to-Quantum example and common cutoff | India Platform Controlling and source owners | Sample identifiers, expected result and agreed as-of basis |
| Obtain final acceptance | Named business approver(s) | Sign-off record and production date |

# 4. Stakeholder questionnaire

Obtain written answers to:

1. Is the controlled Quantum source Asia Daily P&L, Internal Trades FX file, both with defined roles, or another named report?
2. Are the selected Atlas sources and filters complete for India FX trades in I6, IG, IR, IS, and J3?
3. Is the control open-only current/forward, weekly plus month-end, YTD open and settled, or separate outputs?
4. Is matching trade-level first with expiry-month fallback required?
5. How are settled, cancelled, and opposite-direction entries treated?
6. What quantity, amount, FX-rate, date, rounding, and materiality tolerances apply?
7. What is the approved Dept 122 company/status mapping?
8. Who provides final business and finance acceptance?

# 5. Guardrails

- Never request, store, or document credentials or secret-bearing connection strings.
- Do not infer that no Atlas records means no India FX activity.
- Do not treat Asia Daily P&L and the Internal FX file as equivalent without lineage evidence.
- Do not implement open-only or YTD logic as a silent default.
- Do not infer a trade key from similarly named fields.
- Treat missing mappings and source freshness failures as visible exceptions.
- Keep TERM out of this workstream unless a separately approved scope change is made.
- Remote SQL is read-only and requires prior confirmation of server, database, schema/object, filters, and sampling or profiling scope.

