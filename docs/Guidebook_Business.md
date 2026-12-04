# India Atlas V1-Quantum FX Reconciliation - Business

# Table of Contents

- [1. Executive summary](#1-executive-summary)
- [2. Scope and users](#2-scope-and-users)
- [3. Stakeholders and observed ownership](#3-stakeholders-and-observed-ownership)
- [4. Confirmed operating guidance](#4-confirmed-operating-guidance)
- [5. Decisions blocking production](#5-decisions-blocking-production)

**Working baseline:** [Guidebook index](./India_Atlas_V1_Quantum_FX_Recon_Guidebook.md). **Evidence basis:** project brief, cut-off 23 November 2026, and the dated clarification below.

# 1. Executive summary

The project aims to automate a repeatable control comparing India FX activity from Atlas V1 and Quantum and identifying missing, unmatched, incorrectly settled, or unmapped trades.

The evidence describes three related control purposes:

1. **Weekly trade-entry completeness:** current-month Quantum trades are checked for Atlas entry and missing entries are raised to traders.
2. **Open-position reconciliation:** active positions are compared using maturity/expiry month, including forward months.
3. **YTD lifecycle review:** a broader review of open and settled trades was requested; implementation and acceptance remain unresolved.

Production acceptance must explicitly state which controls are delivered. The solution remains development analysis until the unresolved source, population, matching, tolerance, mapping, and acceptance decisions are approved.

# 2. Scope and users

| Area | Position |
| --- | --- |
| Businesses | India Oilseeds, Grains/Pulses, Rice, Sugar (IS), and J3 (`IN02-FFS`) |
| Systems | Atlas V1 and Quantum-origin data |
| Users | India Platform Controlling, Finance Controlling, BI, and traders receiving exceptions |
| Operational window | Current maturity/expiry month onward, with no fixed forward-month cap |
| In scope | Source freshness, mapping quality, trade-level exceptions, and expiry-month net-position checks |
| Separate | TERM reconciliation; it is not part of this guidebook |
| Not yet approved | Open-only versus YTD open plus settled population and materiality thresholds |

**Earlier development scope decision, 3 December 2026 (Bee Kian Ong, this session; superseded below):** exclude sugar from the PBIP reconciliation, retaining Oilseeds, Grains/Pulses, and Rice. The user first limited the exclusion to analysis, then requested a PBIP update using pbi-cli. This was a scope decision, not a claim that Atlas company IS has no 2026 FX trades. See the [historical implementation validation](./Guidebook_Validation.md#14-sugar-exclusion---3-december-2026).

**Confirmed replacement development scope decision, 3 December 2026 (Bee Kian Ong, this session):** include Atlas IS and J3 alongside I6, IG, and IR; restore Quantum `IN02-SUGAR` and add `IN02-FFS`. The user supplied J3's counterparty as `IN02-FFS`; detailed department/risk-center and trade matching remain unvalidated. PG stays outside the `allfut` population. This supersedes the earlier sugar exclusion, not the unresolved production acceptance gates. See [validation](./Guidebook_Validation.md#15-is-and-j3-inclusion---3-december-2026).

**Development sign decision, 3 December 2026 (Bee Kian Ong, this session):** flip Atlas sell amounts and retain buy signs for a separate comparison key; flag trade-date differences for review rather than excluding candidates. This is not finance approval of the sign convention or production matching. See [validation](./Guidebook_Validation.md#17-sign-adjusted-comparison-key---3-december-2026).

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

**User clarification, 2 December 2026:** the Quantum file is expected each weekday with the latest update, and Atlas V1 must be queried through the SQL database. The user stated that the controlled Quantum source is not yet decided and no previously checked Atlas-to-Quantum example was available. This clarification does not approve an exact source, cutoff, SQL scope, or matching rule.

# 5. Decisions blocking production

1. Validate the Atlas source population and filters for I6, IG, IR, IS, and J3.
2. Resolve whether the controlled Quantum source is Asia Daily P&L, the Internal Trades FX file, or a governed combination.
3. Approve open-only current/forward positions, weekly plus month-end controls, YTD open and settled trades, or separate outputs.
4. Approve the trade-level key and fallback expiry-month aggregation key.
5. Formalize opposite-direction cancellation and expiry-month netting rules with examples.
6. Approve sign, currency, unit, date, rounding, and conversion rules.
7. Define quantity, amount, FX-rate, and date tolerances and the finance owner.
8. Complete profit/risk-center mapping and confirm Dept 122 company, status, and activity.
9. Name the final sign-off owner(s), acceptance date, and production criteria.

