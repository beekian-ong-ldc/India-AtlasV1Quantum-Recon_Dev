# India Atlas V1-Quantum FX Reconciliation - Questions for Anamika (updated 10 December 2026)

# Table of Contents

- [1. How to answer](#1-how-to-answer)
- [2. Control scope](#2-control-scope)
  - [2.1 Control outputs](#21-control-outputs)
  - [2.2 Population and open months](#22-population-and-open-months)
  - [2.3 Currency pairs](#23-currency-pairs)
  - [2.4 Dept 122](#24-dept-122)
- [3. Sources and matching](#3-sources-and-matching)
  - [3.1 Quantum source](#31-quantum-source)
  - [3.2 Amount and lot differences](#32-amount-and-lot-differences)
  - [3.3 FX rate precision](#33-fx-rate-precision)
  - [3.4 Rollover aggregation](#34-rollover-aggregation)
- [4. Lifecycle entries](#4-lifecycle-entries)
  - [4.1 Sweeps](#41-sweeps)
  - [4.2 Month-end close-outs](#42-month-end-close-outs)
  - [4.3 Inter-platform transfers](#43-inter-platform-transfers)
  - [4.4 Cancellations](#44-cancellations)
- [5. Residuals and allocations](#5-residuals-and-allocations)
  - [5.1 Atlas and Quantum differences](#51-atlas-and-quantum-differences)
  - [5.2 Cross-centre allocations](#52-cross-centre-allocations)
- [6. Thresholds, ownership and report](#6-thresholds-ownership-and-report)
  - [6.1 P&amp;L materiality](#61-pl-materiality)
  - [6.2 Exception review](#62-exception-review)
  - [6.3 Sign-off](#63-sign-off)
  - [6.4 Report format](#64-report-format)

# 1. How to answer

This is the remaining question list for the development report `India_Atlas_V1_Quantum_Recon_Semantic`. It reflects the 9 December 2026 working clarification recorded in the [Business guidebook](./Guidebook_Business.md#21-9-december-2026-clarification) and the user's 10 December updates. Except for the user-reported guidance in 5.1, the directions are not attributed to Anamika; production sign-off remains outstanding.

**Later development clarification:** the user limited exact lot matching to rollovers and requested two-, three- and four-decimal truncated rate columns for both systems. These changes supersede conflicting lot and rate statements below; see the [latest business direction](./Guidebook_Business.md#22-10-december-2026-questionnaire-direction). The questionnaire's checked answers remain historical proposals, not finance approval.

The checked options include existing working directions and **proposed answers from the 10 December analysis**, not approvals. Anamika and the relevant Finance Control owners should confirm or correct them. Tick one option per question, or more where stated. Use **Other** for a different answer and add comments. Answered working directions have been removed from the questions: same-month maturity dates may match with a comment; different trade dates may match with a flag and no day limit, subject to other criteria; trades must not match across profit centres; and only rollover trades may be aggregated.

The 10 December analysis used read-only `pbi` DAX against the loaded Desktop connection `IndiaReconDept122`, not a refreshed or independently verified source extract. Its USD/INR reconciliation uses development v0.2.0 rules, including a 1 USD-equivalent matching tolerance and a 1 USD net-position closure test; neither is an approved finance rule. See the [design](./Guidebook_Design.md#21-inr-reconciliation-v020---8-december-2026) and [validation](./Guidebook_Validation.md#111-inr-reconciliation-v020---8-december-2026). Source cutoffs, completeness and accounting treatment remain unresolved.

# 2. Control scope

## 2.1 Control outputs

Should trade matching and realised P&L be separate controls, or should one be the headline control?

**Proposed:** Review weekly trade-entry completeness and settled realised P&L as separate controls, with open-position monitoring distinct from both. The 8 December model made P&L the headline and trade matching the drill-down; that design is not finance-approved.

- [X] A. Separate trade-matching and realised-P&L controls, each with its own review
- [ ] B. Realised P&L is the control; trade matching explains differences
- [ ] C. Trade matching is the control; P&L is supporting information
- [ ] Other: ______________________________

## 2.2 Population and open months

Which trades and maturity months should the control cover, and how should a month that is still open be presented?

**Working direction:** Include open and settled trades with maturity from October 2026 onward. Exclude earlier maturity data; it was reconciled manually, as reported by the user. Distinguish operational open positions from the settled lifecycle review; a residual for an open position is not necessarily a realised P&L difference.

- [ ] A. Open positions only, from October 2026 onward
- [X] B. Open and settled trades with maturity from October 2026 onward
- [ ] C. Separate operational open-position and YTD lifecycle outputs
- [ ] Other population: ______________________________

- End month / as-of cutoff: **Proposed:** no fixed forward-month cap; record and agree a common Atlas/Quantum as-of cutoff and show source-coverage exceptions: ______________________________
- Open-month presentation or exclusion rule: **Proposed:** show open positions and their net differences separately; do not present their residual as settled realised P&L. Define how genuinely settled items within a still-open calendar month are treated: ______________________________

## 2.3 Currency pairs

Should scope include any currency pair related to an in-scope profit centre and counterparty, and should the report show both currency legs?

**Working direction:** Include relevant pairs, including MYR/USD, and show both legs. Exact currency-specific comparison and tolerance rules remain open.

- [X] A. Confirm this direction
- [ ] B. Include only these pairs: ______________________________
- [ ] C. Other: ______________________________

- Currency leg fields or presentation needed: **Proposed:** show pair, direction, both currency codes and signed amounts, rate, profit centre and maturity; confirm pair orientation, conversion and comparison rules. The 10 December snapshot contains USD/INR and USD/MYR Quantum legs and Atlas `NSEMYR` rows, but the development INR reconciliation does not establish a USD/MYR match.

## 2.4 Dept 122

What is the correct company, status and activity mapping for Dept 122?

**Context:** The historical evidence refers to both IG / Other Feed Grains and I6 / LDCINOIL, and notes no position in one discussion. Do not infer current activity from the mapping alone.

- [ ] A. IG / Other Feed Grains; active
- [ ] B. IG / Other Feed Grains; inactive or no current position
- [ ] C. I6 / LDCINOIL
- [ ] D. Mapping varies by report or period; explain: ______________________________
- [X] Other: follow cmy102_dept in the pbip and ignore the old mapping as there were changes

# 3. Sources and matching

## 3.1 Quantum source

Which exact daily Quantum report/file is authoritative, and what report date or cutoff should the reconciliation use?

**Working direction:** Use the latest daily Quantum P&L file. The exact artifact and common Atlas/Quantum cutoff are not yet confirmed. Do not add CTS or ticket-specific rules when those fields are absent from the daily source.

- [X] A. Confirm the latest daily Quantum P&L file; identify its name/location: the power query 'QuantumFile' is set to load the latest Quantum P&L file.
- [ ] B. Use another daily report/file; identify it and its cutoff: ______________________________
- [ ] C. Other: ______________________________

- **Still required:** confirm the selected filename/location, report date, file timestamp and common Atlas/Quantum cutoff: ______________________________

## 3.2 Amount and lot differences

What amount and lot differences can be considered for a match? Tick complementary options as applicable.

**Working direction:** With exact matching lots and all other required match criteria met, match amount differences up to and including 100 units of the compared currency and flag any nonzero difference. Leave differences above 100 unmatched and flagged. Apply the same numeric threshold and exact lot rule to other currencies. Individual approval is not required for an amount difference within the threshold.

- [X] A. Confirm the 100-unit threshold and flag any amount difference.
- [ ] B. Use another INR candidate-review limit: ₹ ______
- [ ] C. Exact amount and lot match only
- [ ] D. Other-currency amount limits: ______________________________

- Lot difference rule: Exact lot match; flag and leave unmatched when lots differ. Confirm comparable lot units and source fields: ______________________________

- [ ] Other: Hard match on lot. Flag and unmatch for not exact lot match

**Limit:** The amount threshold is separate from monthly P&L materiality. The development reconciliation table does not expose a lot field, so it has not validated the exact-lot rule.

## 3.3 FX rate precision

Please confirm the rate comparison rule, including boundaries and rates stored at precisions other than two or three decimal places.

**Working direction:** Truncate excess Quantum rate precision to Atlas stored precision. Identical rates are the baseline. For otherwise eligible records with the same maturity month and exact matching lots, a small nonidentical rate may be flagged as a candidate: less than 0.05 for Atlas rates stored to two decimals, or less than 0.005 for rates stored to three decimals. The boundary, other precisions and comparison order are unresolved.

- [ ] A. Confirm the working direction; boundary and comparison order:
- [X] B. Use another rate rule: when Quantum is 4 decimals, Atlas is 3 decimals; Quantum is 3 decimals, Atlas 2 or 3 decimals.
- [ ] C. Nonidentical rates are never match candidates
- [ ] Other: ______________________________

**Proposed clarification:** First verify the other required match attributes, then truncate excess Quantum precision to the verified Atlas stored precision. For otherwise eligible candidates, use strict `< 0.05` and `< 0.005` boundaries for two- and three-decimal Atlas rates respectively; flag a boundary or unsupported precision for review. Confirm the comparison order and the actual stored precision representation; displayed decimal places alone do not prove it.

## 3.4 Rollover aggregation

What grouping and review rules should apply when several rollover trades are considered together?

**Working direction:** Aggregation is limited to rollover trades in the same maturity month, with matching lot and FX rate. Atlas memo text containing `roll` identifies a candidate for review but does not prove that it is a rollover.

- [ ] A. Confirm; group by:
- [X] B. Propose rollover identifier or other evidence: give them a rollover group name. Add a column for this group name. When it's a rollover, this column should be filled. Add another column for the total. Each trade shows the same aggregated total if shares the same group.
- [ ] C. Do not aggregate; review each trade separately

- Rule for multiple or ambiguous candidate groups: **Proposed:** propose evidence of the rollover identity; `roll` in a memo is a candidate only. Group within the same profit centre and maturity month, currency/pair, lot, rate and direction, subject to confirmed group rules. If more than one group is plausible, leave unmatched and assign for controller review.

- [ ] Other: ______________________________

# 4. Lifecycle entries

## 4.1 Sweeps

How should sweep entries affect the realised-P&L control, and what exceptions should be raised?

**Working direction:** Show sweeps separately as Atlas-only entries; no Quantum match is required. GnO, pulses, oil and palm oil sweeps are expected to stop for maturity months from October 2026. Rice retains sweeps, as do cotton, coffee and FFS, without expanding the documented counterparty scope.

- [X] A. Confirm separate presentation and no Quantum match; exclude their P&L effect
- [ ] B. Confirm separate presentation and no Quantum match; include their P&L effect
- [ ] C. Other P&L treatment: ______________________________

- Expected-sweep rule or exceptions by counterparty: **Proposed:** flag GnO, pulses, oil and palm oil sweep candidates with maturity from October 2026; separately show expected Rice and in-scope FFS sweeps. Confirm other counterparties without expanding scope. Review memo classifications before deciding that a flagged row is an actual sweep. The 10 December development snapshot labels 52 October OILS soya-centre rows as sweeps; investigate them.

## 4.2 Month-end close-outs

How should Atlas month-end close-outs affect the realised-P&L control?

**Working direction:** Show month-end close-outs separately for review. Do not infer an individual Quantum match or the absence of a counterpart from ticket identifiers when those fields are absent from the daily source.

- [ ] A. Exclude from realised P&L
- [ ] B. Include in realised P&L
- [ ] C. Show separately and report P&L impact separately
- [X] Other: Add a slicer allowing users to include Atlas-only deals, Quantum-only deals, or both in the settled-month realised-P&L comparison. The slicer affects one-sided deals, not matched deals; show month-end close-outs and their P&L effect separately. Do not infer individual Quantum matches from ticket IDs. Flag residuals and source limitations.

## 4.3 Inter-platform transfers

Please confirm the treatment of Atlas inter-platform transfers and their P&L effect.

**Context:** Workbook analysis suggests the transfers explain much of the OILS residual, but the cause and control treatment are not confirmed. Do not match a transfer across profit centres; flag a possible counterpart for review.

- [ ] A. Retain the transfer in realised P&L and show its effect separately
- [ ] B. Exclude it from realised P&L and show it as a separate lifecycle item
- [X] C. Other: Include the realised P&L effect of an inter-platform transfer in the total for settled months, and disclose it separately as a transfer/close-out adjustment. Do not treat the transfer notional itself as P&L. Reconcile only within the same profit centre; flag a counterpart recorded under another centre for allocation review rather than netting it across centres. Exclude open-month amounts from realised P&L pending settlement.

- Required evidence and reviewer for a transfer candidate: **Proposed:** retain the Atlas entry and memo, corresponding Quantum deal where available, currency legs and amounts, rates, maturity month, profit centre, source references and cutoff. The relevant counterparty controller reviews the evidence; the company Finance Control owner approves the treatment. Flag a different-centre candidate for allocation review rather than matching across centres.

The one-sided-deal slicer in 4.2 affects a transfer only when it is classified as a one-sided deal; it does not remove a matched transfer. Do not count the same realised effect twice as both a transfer and a close-out.

## 4.4 Cancellations

What worked examples and status rules should be used to validate cancellations and opposite-direction entries?

**Working direction:** Review the net position by expiry month rather than assuming that opposite-direction trades cancel one-for-one. The examples, timing and treatment of remaining long/short positions still need business validation.

- [X] A. Confirm; provide examples and expected result: **Proposed test:** within the same centre, currency and expiry month, a long 100 and short 60 leave a net long 40; do not label them fully cancelled. Equal opposite positions net to zero but still require documented lifecycle and settlement evidence. Obtain real Atlas/Quantum examples and expected results from Anamika.
- [ ] B. Use a trade-by-trade cancellation rule; specify it: ______________________________
- [ ] C. Other: ______________________________

**Candidate for investigation, not a validated cancellation:** in the 10 December development snapshot, October OILS soya `2210008700` shows about ₹7.645M residual, ₹7.644M estimated transfer effect and ₹384 unexplained. Validate the underlying transfer and close-out before using it as a worked example. The development 1 USD closure test is not approved.

# 5. Residuals and allocations

## 5.1 Atlas and Quantum differences

How should differing Atlas and Quantum bookings be resolved for in-scope trades?

**User-reported guidance, 10 December 2026:** Anamika said Quantum is correct; correct the Atlas deal when the systems differ. This is reported guidance, not evidence that an individual correction has been made or that production sign-off is complete.

- [ ] A. Atlas rate/booking is correct; Quantum should be investigated
- [X] B. Quantum is correct; correct the Atlas deal
- [ ] C. Both are valid entries; explain the difference: ______________________________
- [ ] D. Keep unmatched and assign for investigation
- [ ] Other: ______________________________


## 5.2 Cross-centre allocations

When records appear to be allocated to different profit centres, should the outcome be an exception only, or should a source correction also be required?

**Working direction:** Do not match across profit centres; flag possible counterparts for review. Exclude trades with maturity before October 2026 from this reconciliation because they were reconciled manually, as reported by the user.

- [ ] A. Flag for review only; do not correct either source without separate approval
- [ ] B. Require correction in Atlas when the allocation is confirmed wrong
- [ ] C. Require correction in Quantum when the allocation is confirmed wrong
- [X] D. Other: Exclude pre-October 2026 maturity data; apply the current rule to in-scope trades and flag cross-centre counterparts.

- Reviewer / correction owner: **Proposed:** the relevant counterparty controller reviews; the responsible source owner investigates and implements a correction only after Finance Control approval. Confirm names: ______________________________

Do not match or net across profit centres.

# 6. Thresholds, ownership and report

## 6.1 P&L materiality

What unexplained realised P&L per profit centre per month is acceptable without investigation?

**Note:** This is separate from the 100-unit trade amount-matching threshold in [3.2](#32-amount-and-lot-differences).

- [X] A. ₹0; investigate every difference
- [ ] B. Up to ₹ ______ per centre per month
- [ ] C. Up to ______ % of the centre's monthly realised P&L
- [ ] Other: ______________________________

## 6.2 Exception review

The working direction is for the relevant counterparty controller to review exceptions. Who is the named reviewer for each counterparty, and how often should review occur?

- Counterparty / reviewer / cadence: **Proposed:** name a controller and backup for each in-scope counterparty. Review current-month entry exceptions weekly and settled P&L, lifecycle and allocation exceptions at month-end. Names and backups to confirm: ______________________________

- [ ] A. Weekly
- [ ] B. Month-end only
- [X] C. Both weekly and month-end
- [ ] Other: ______________________________

## 6.3 Sign-off

Who approves the control logic and monthly result, and what must be true for sign-off? (Tick all that apply.)

- [ ] A. Anamika
- [ ] B. Arun
- [ ] C. Ravneet
- [X] D. Finance Control owner: by company
- [X] E. Every exception has an owner and status
- [X] F. Unexplained P&L is within the approved materiality in [6.1](#61-pl-materiality)
- [X] G. Other acceptance criterion: **Proposed:** source identity, common cutoff, coverage and open/settled treatment are verified; record rule version and approval. Under the proposed ₹0 threshold, require no unexplained settled P&L or a separately documented and approved exception.

## 6.4 Report format

What else is required for review beyond the working direction to report by profit/risk centre and show both currency legs? Tick all that apply.

- [X] A. Profit/risk centre level is enough
- [ ] B. Add department level, where mapping is validated
- [X] C. Add exception status/comment and reviewer fields
- [X] D. Export to Excel for month-end evidence
- [ ] E. Other: ______________________________
