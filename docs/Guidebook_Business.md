# India Atlas V1-Quantum FX Reconciliation - Business

# Table of Contents

- [1. Executive summary](#1-executive-summary)
- [2. Scope and users](#2-scope-and-users)
  - [2.1 9 December 2026 clarification](#21-9-december-2026-clarification)
  - [2.2 10 December 2026 questionnaire direction](#22-10-december-2026-questionnaire-direction)
  - [2.3 USD notional review decision - 14 December 2026](#23-usd-notional-review-decision---14-december-2026)
  - [2.4 USD P&L page decision - 14 December 2026](#24-usd-pl-page-decision---14-december-2026)
- [3. Stakeholders and observed ownership](#3-stakeholders-and-observed-ownership)
- [4. Confirmed operating guidance](#4-confirmed-operating-guidance)
- [5. Decisions blocking production](#5-decisions-blocking-production)

**Working baseline:** [Guidebook index](./India_Atlas_V1_Quantum_FX_Recon_Guidebook.md). **Evidence basis:** project brief, cut-off 23 November 2026, and the dated clarifications below.

# 1. Executive summary

The project aims to automate a repeatable control comparing India FX activity from Atlas V1 and Quantum and identifying missing, unmatched, incorrectly settled, or unmapped trades.

The evidence describes three related control purposes:

1. **Weekly trade-entry completeness:** current-month Quantum trades are checked for Atlas entry and missing entries are raised to traders.
2. **Open-position reconciliation:** active positions are compared using maturity/expiry month, including forward months.
3. **Lifecycle review:** a broader review of open and settled trades was requested. The later working direction starts at October 2026, not the beginning of the calendar year; implementation and acceptance remain unresolved.

Production acceptance must explicitly state which controls are delivered. The solution remains development analysis until the unresolved source, population, matching, tolerance, mapping, and acceptance decisions are approved.

# 2. Scope and users

| Area | Position |
| --- | --- |
| Businesses | India Oilseeds, Grains/Pulses, Rice, Sugar (IS), and J3 (`IN02-FFS`) |
| Systems | Atlas V1 and Quantum-origin data |
| Users | India Platform Controlling, Finance Controlling, BI, and traders receiving exceptions |
| Operational window | Current maturity/expiry month onward for the open-position view, with no fixed forward-month cap; the broader working population is below |
| In scope | Source freshness, mapping quality, trade-level exceptions, and expiry-month net-position checks |
| Separate | TERM reconciliation; it is not part of this guidebook |
| Working population | Open and settled trades maturing from October 2026 onward; see [section 2.2](#22-10-december-2026-questionnaire-direction). Production acceptance remains open. |

**Earlier development scope decision, 3 December 2026 (Bee Kian Ong, this session; superseded below):** exclude sugar from the PBIP reconciliation, retaining Oilseeds, Grains/Pulses, and Rice. The user first limited the exclusion to analysis, then requested a PBIP update using pbi-cli. This was a scope decision, not a claim that Atlas company IS has no 2026 FX trades. See the [historical implementation validation](./Guidebook_Validation.md#14-sugar-exclusion---3-december-2026).

**Confirmed replacement development scope decision, 3 December 2026 (Bee Kian Ong, this session):** include Atlas IS and J3 alongside I6, IG, and IR; restore Quantum `IN02-SUGAR` and add `IN02-FFS`. The user supplied J3's counterparty as `IN02-FFS`; detailed department/risk-center and trade matching remain unvalidated. PG stays outside the `allfut` population. This supersedes the earlier sugar exclusion, not the unresolved production acceptance gates. See [validation](./Guidebook_Validation.md#15-is-and-j3-inclusion---3-december-2026).

**Development sign decision, 3 December 2026 (Bee Kian Ong, this session):** flip Atlas sell amounts and retain buy signs for a separate comparison key; flag trade-date differences for review rather than excluding candidates. This is not finance approval of the sign convention or production matching. See [validation](./Guidebook_Validation.md#17-sign-adjusted-comparison-key---3-december-2026).

**Development reconciliation rules, 8 December 2026 (Bee Kian Ong, this session):** these are development decisions, not finance sign-off; production approval remains under [section 5](#5-decisions-blocking-production).

The later [9 December clarification](#21-9-december-2026-clarification) and [10 December questionnaire direction](#22-10-december-2026-questionnaire-direction) supersede conflicting development directions below; v0.2.0 has not been updated to implement them.

| Area | Decision |
| --- | --- |
| Quantum source | The latest daily SharePoint Quantum P&L file. The [internal FX workbook](../Internal%20FX%20File%2016%20OCT.%202026.xlsx) and [YTD P&L workbook](../PF%20wise%20-YTD%20PNL%20Data%20-%20SEP%2726.xlsx) are reference only and must not be loaded into the model |
| Out of scope | Cotton, Coffee, Corporate (SERVICE) and DNSB; USD/MYR; CTS deals |
| Period | Month to month by maturity month: January compared with January, February with February, and so on to November 2026 |
| Control levels | Test both trade-level matching and PF-level YTD realised P&L; report at Profit/Risk Center level |
| Maturity | A match requires maturity in the same month; a different date within that month (for example Atlas 31 March versus Quantum 30 March) is matched with a comment |
| Trade date | A different trade date is not a match; flag it with a comment |
| Amount | When trade date, maturity, rate and other attributes agree, a small amount difference is matched with a comment. No numeric limit was stated; the IG `26847/27488` to Quantum `11210756` ₹0.01 difference is a review example |
| Aggregation | Several trades may match on summed amount only at the same rate |
| OILS palm and meals | Include Profit/Risk Centers `2210008900` and `2210008600` only if they exist in the Atlas model; otherwise exclude |
| Sweeps, month-end close-outs and cancellations | Unresolved; SME to be confirmed. Do not treat `SWPINTPL` sweeps or bulk close-outs as trade matches until decided. `SWPINTPL` also holds inter-platform hedge transfers that do exist in Quantum ([validation](./Guidebook_Validation.md#110-workbook-based-trade-and-pl-tests---8-december-2026)) |

See the [validation results](./Guidebook_Validation.md#110-workbook-based-trade-and-pl-tests---8-december-2026) that informed these decisions.

## 2.1 9 December 2026 clarification

**Source and status:** Bee Kian Ong, this session, following the annotated `Questions_for_Anamika_2026-12-08.pdf` and additional notes. These are working requirements, not production finance sign-off; the specific annotations and user interpretations should be confirmed with Anamika. The earlier project brief has a 23 November evidence cutoff.

**Historical direction:** The 10 December questionnaire updates supersede conflicting entries below; see [section 2.2](#22-10-december-2026-questionnaire-direction).

| Area | Working direction |
| --- | --- |
| Period and currencies | Include maturity months from October 2026 onward. Include any currency pair related to the in-scope profit center and counterparty, including MYR/USD; show both currency legs. This supersedes the earlier USD/MYR exclusion. Exact open/settled population and end date remain unresolved. |
| Quantum | Quantum is the source of truth for correcting Atlas differences. The exact authoritative daily artifact remains to be confirmed. Do not add CTS or ticket fields unless they are present in the daily P&L file; do not apply CTS- or ticket-specific rules for these cases. Different recording methods are a possible explanation, not a confirmed cause. |
| Maturity and trade date | Require the same maturity month. Different days within that month are matched with a comment. Different trade dates may match with a flag and no day limit, subject to the other matching criteria. |
| Amount | A fixed INR difference of up to ₹100 is a proposed candidate-review ceiling, not automatic match approval. Case-by-case review remains necessary; thresholds for other currencies and lot differences are unresolved. |
| Rate | Truncate excess Quantum rate precision to Atlas stored precision. Identical rates are the baseline. When maturity, value and lot are very close, a small nonidentical rate can be matched with a flag: the user specified less than 0.05 for Atlas rates with two decimal places and 0.005 for rates with three decimal places. Otherwise leave unmatched and flag a possible counterpart. The three-decimal boundary, other precisions, precision representation and comparison order need confirmation. |
| Rollovers | Aggregation is permitted only for rollover trades, subject to matching lot and FX rate in the same maturity month. Atlas memo text containing `roll` can identify a candidate for review, not prove a rollover. Grouping and ambiguous-candidate rules remain unresolved. |
| Other centre allocations | Do not match trades across different profit centers; flag possible counterparts for review, including historical reallocations. |
| Sweeps and close-outs | Show sweeps and month-end close-outs separately as Atlas-only entries; no Quantum match is required for sweeps. GnO, pulses, oil and palm oil sweeps are expected to stop for maturity months from October 2026; flag unexpected later sweeps. Rice retains sweeps, as do cotton, coffee and FFS, without expanding the documented counterparty scope. Their effect on P&L remains to be agreed. |
| Review and control | The relevant counterparty controller reviews exceptions. Whether trade matching and realised P&L are separate controls, whether unmatched trades enter P&L, open-month treatment, materiality and final sign-off remain open for Anamika. |

The [historical workbook observations](./Guidebook_Validation.md#112-historical-cts-and-ticket-check---9-december-2026) do not establish current daily-file contents or justify CTS/ticket matching rules.

## 2.2 10 December 2026 questionnaire direction

**Source and status:** Bee Kian Ong's updates in this session and the [questionnaire](./Questions_for_Anamika_2026-12-08.md). These are working directions and proposals, not evidence of production sign-off or of a model change. The user reported that Anamika said Quantum is correct; no direct dated statement from Anamika or completed correction was supplied.

| Area | Latest working direction or proposal |
| --- | --- |
| Controls and scope | Propose separate weekly trade-matching and settled realised-P&L reviews, with open-position monitoring distinct. Include open and settled trades maturing from October 2026 onward; exclude earlier maturities, which the user says were reconciled manually. No fixed forward cap is proposed. A common as-of cutoff, source coverage and treatment of settled items in an open calendar month remain to be agreed. |
| Currencies and source | Include relevant pairs and both currency legs, including MYR/USD. Confirm pair orientation, conversion and comparison. Use the latest daily Quantum P&L file via `QuantumFile`; verify its actual name, timestamp, report date and common cutoff. For Dept 122, the user's working direction is to follow the current `cmy102_dept` lookup rather than the old mapping; company and activity/status remain to be verified. |
| Matching | Require the same maturity month and exact lot match; differing maturity days may match with a comment, and differing trade dates may match with a flag and no day limit, subject to the other criteria. Differing lots remain unmatched and flagged. If other required criteria are met, match amount differences up to and including 100 units of the compared currency and flag nonzero differences; flag and leave larger differences unmatched. The same numeric limit applies to other currencies. No individual approval is required for an amount difference within the limit. This differs from the earlier review-only proposal and is separate from P&L materiality. |
| Rate and rollover | The selected rate alternative states that Quantum with four decimals corresponds to Atlas with three, and Quantum with three decimals to Atlas with two or three; it does not specify a complete rule. Proposed clarification retains truncation to verified Atlas stored precision and strict `< 0.05` / `< 0.005` candidate boundaries for two / three decimal Atlas rates. Comparison order, boundary handling and other precisions remain unconfirmed. Rollover-only aggregation needs evidence and grouping rules; a group label or `roll` memo alone does not establish a rollover. Propose a group name and repeated group total; leave ambiguous groups unmatched for review. |
| Sweeps and close-outs | Show sweeps separately, with no Quantum match required, and exclude their P&L effect. Flag unexpected sweep candidates under the counterparty rules in the questionnaire. Show close-outs separately; do not infer a Quantum match or absence of a counterpart from unavailable ticket fields. A requested slicer selects Atlas-only, Quantum-only, or both one-sided deal populations for settled P&L, without excluding matched deals. |
| Transfers and cancellations | Include settled inter-platform transfer P&L effect separately, without treating notional as P&L or double counting close-out effects. The slicer affects a transfer only if it is classified as one-sided. Do not match or net across profit centers; flag possible counterparts. Review gross and net positions by expiry month, but obtain business-validated cancellation examples and settlement rules. |
| Correction and review | The user reported Anamika's direction that Quantum is correct and differing Atlas deals should be corrected. Record and investigate exceptions and use the applicable source-correction approval process; no individual source correction is evidenced. Propose weekly and month-end counterparty-controller review; named reviewers and backups remain open. |
| Acceptance and output | Proposed unexplained settled P&L materiality is ₹0 per center/month; investigate every difference, with any sign-off exception separately documented and approved. Propose company Finance Control owner sign-off, exception owner/status, verified cutoff and coverage, and recorded rule version. Show profit/risk center, both legs, exception status/comment and reviewer; export month-end evidence to Excel. |

The [mapping guidebook](./Guidebook_Data_Mapping.md#4-mapping-controls-and-gaps) records the unresolved comparable-lot lineage. Historical workbook findings remain in the [validation guidebook](./Guidebook_Validation.md#110-workbook-based-trade-and-pl-tests---8-december-2026) as evidence, not an instruction to reopen pre-October reconciliation.

**Further development direction, 10 December 2026 (Bee Kian Ong, this session):** the user clarified that exact lots apply only to rollovers, which remain review-only until comparable lots and grouping are established. The user specified rate differences below `0.05` for a three-decimal Quantum rate and below `0.005` for a four-decimal Quantum rate, and truncation of the rate with more significant figures per deal. The user accepted numerical precision assumptions and a flagged USD/MYR development mapping, retained the existing five counterparties, and requested development version `0.3.0`. Precision representation, comparable lot units and finance acceptance remain unresolved. Both restored Quantum lot fields were zero in the in-scope FX snapshot; see [validation 1.14](./Guidebook_Validation.md#114-quantum-lot-fields---10-december-2026). The one-sided-deal slicer and settled-P&L control are not implemented. See the [implemented development design](./Guidebook_Design.md#22-multi-currency-development-view-v030---10-december-2026).

**Later clarification, 10 December 2026 (Bee Kian Ong, this session):** require an exact lot match for rollover matching only, rather than for every trade. Keep the existing five in-scope counterparties and include their relevant currency pairs. Show Atlas and Quantum rates truncated to two, three and four decimal places; original source precision remains uncertain and must be flagged for review. Rollover candidates remain review-only until identification and grouping rules are established. These directions supersede conflicting lot and currency-scope statements above for development, not production finance approval.

**Additional development choices, 10 December 2026 (Bee Kian Ong, this session):** use signed Atlas `NSEMYR` `ConValue` against the Quantum USD/MYR MYR leg as a flagged candidate mapping; use minimum numeric decimal places as a flagged development assumption when original rate precision is unavailable. Keep the legacy P&L page visible with an explicit settlement-unverified warning. These are not evidence of finance approval or validated settlement; the exploratory MYR check and its limitations are in [validation 1.14](./Guidebook_Validation.md#114-quantum-lot-fields---10-december-2026).

## 2.3 USD notional review decision - 14 December 2026

**Approved for development:** Bee Kian Ong, this session, 14 December 2026. After investigation distinguished USD notionals from actual P&L, the user explicitly chose **USD notional comparison**, signed Atlas lots against Quantum's USD leg, and requested 2026 YTD. This changes the former P&L page's purpose; it does not approve or implement a realised-P&L control.

- Use the `FX matched comparison` theme and Month, Risk Center and Currency Pair slicers; omit Comparison Categories.
- Follow USD/INR logic. Do not extend the notional calculation to USD/MYR.
- Accept absolute USD differences **up to and including 1** on existing paired candidates only. The user explained that Atlas lots do not retain decimals. Do not apply a pass/fail tolerance to aggregate differences or change the existing candidate-pairing rules.
- Separate open/source-review groups from net-flat groups and state that settlement is unverified.
- Source/cutoff acceptance, finance sign-off and actual settled P&L remain unresolved. The other FX pages keep their October-onward scope.

Implementation and field lineage are canonical in [Design 2.5](./Guidebook_Design.md#25-usd-notional-comparison---14-december-2026) and [Data Mapping 3.5](./Guidebook_Data_Mapping.md#35-usd-notional-review---14-december-2026).

## 2.4 USD P&L page decision - 14 December 2026

**Approved for development:** Bee Kian Ong, this session, 14 December 2026. Supersedes the notional page in [2.3](#23-usd-notional-review-decision---14-december-2026); the user asked for month-to-month USD P&L totals with separate Quantum and Atlas columns.

- Remove the notional comparison from the page.
- Value Atlas with Quantum's monthly `FX_Fwd_Factor` and `Discount Factor`: `(Atlas USD net + Atlas INR / FX_Fwd_Factor) x Discount Factor`. Not finance-approved.
- Show unmatured months at MTM. The user was unsure which Quantum basis applies, so show realised/MTM as the comparison and Quantum `YTD PnL (USD)` as a reference only.
- Rebind Month and Risk Center slicers to the P&L table; drop Currency Pair (USD/INR only). Rows expand from month to risk center.
- Unresolved: whether finance accepts Quantum rates for Atlas valuation, and which Quantum basis is authoritative.

Implementation is in [Design 2.6](./Guidebook_Design.md#26-usd-pl-page---14-december-2026).

# 3. Stakeholders and observed ownership

| Stakeholder | Observed role | Current dependency |
| --- | --- | --- |
| Keyu Zhang | Sponsor, solution lead, and BI/data-design decision maker | Final source architecture and Atlas/Quantum escalation |
| Anamika Thakur | India Platform Controlling SME | Population, maturity date, cancellation logic, Dept 122, and exception sign-off |
| Ramesh Sahu | Quantum file/report process SME | Exact Quantum report definition and file lineage |
| Manish Sharma | Finance Controlling SME | Daily P&L versus internal FX file and profit/risk-center ownership |
| Arun Sinha | Main FX reconciliation stakeholder | Cadence, population, matching, and business acceptance |
| Ravneet Kaur | India Platform Controlling contact | Joint acceptance to be confirmed |
| Abhishek Khandelwal | Mapping contact | Profit/risk-center completion |

# 4. Confirmed operating guidance

| Area | Guidance | Status |
| --- | --- | --- |
| Quantum path | Use the latest available daily Quantum P&L file from the shared folder | Confirmed technical direction |
| File history | Do not retain daily file history in the operational source unless separately approved | Confirmed technical direction |
| Date basis | Use maturity/expiry date; prompt month means maturity date | Confirmed |
| Start date | Start from the current month for the operational open-position view | Confirmed for that view |
| End date | No fixed end-date cap; forward positions may extend further | Confirmed for that view |
| Weekly process | Focus on current-month trade-entry completeness | Confirmed |
| Current owners | Arun, Ravneet, and Anamika are the identified India Platform Controlling contacts | Confirmed observed ownership |

**User clarification, 2 December 2026:** the Quantum file is expected each weekday with the latest update, and Atlas V1 must be queried through the SQL database. The user stated that the controlled Quantum source is not yet decided and no previously checked Atlas-to-Quantum example was available. This clarification does not approve an exact source, cutoff, SQL scope, or matching rule. The [8 December 2026 development rules](#2-scope-and-users) later named the daily SharePoint P&L file as the Quantum source for development.

# 5. Decisions blocking production

1. Validate the Atlas source population and filters for I6, IG, IR, IS, and J3.
2. Confirm the controlled daily Quantum P&L artifact, ownership, report date and cutoff; any equivalence to the reference Internal Trades FX file remains unverified.
3. Confirm production acceptance of the October-onward open-and-settled population, separate control outputs, common cutoff and open-month treatment.
4. Approve the trade-level key and rollover-only aggregation grouping; do not treat general expiry-month aggregation as an accepted trade match.
5. Formalize opposite-direction cancellation, `SWPINTPL` sweep, month-end close-out and expiry-month netting rules with examples (SME to be confirmed).
6. Approve sign, currency, unit, date, rounding, and conversion rules.
7. Validate the working exact-lot and 100-unit amount rules, resolve FX-rate precision and boundary rules, and obtain finance acceptance of materiality and control logic.
8. Complete profit/risk-center mapping and confirm Dept 122 company, status, and activity. The loaded model maps IG/`0122` Cash Yellow Peas to `2010004900` (user-confirmed correct); the lookup also has a PG/`0122` row at that center, while PG is excluded from `allfut`. Current status/activity and historical I6/LDCINOIL references remain unresolved; see [mapping 3.3](./Guidebook_Data_Mapping.md#33-dept-122-loaded-model-observation---10-december-2026) and [validation 1.13](./Guidebook_Validation.md#113-dept-122-loaded-model-mapping---10-december-2026).
9. Name the final sign-off owner(s), acceptance date, and production criteria.

