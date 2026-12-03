# India Atlas V1-Quantum FX Reconciliation Guidebook

# Table of Contents

- [1. Purpose and status](#1-purpose-and-status)
- [2. Guidebook sections](#2-guidebook-sections)
- [3. Evidence and update rules](#3-evidence-and-update-rules)

# 1. Purpose and status

This folder is the working source of truth for the India Atlas V1-Quantum FX reconciliation. Maintain the Markdown here; use the project brief and project artifacts as supporting evidence. The source brief has an evidence cut-off of 23 November 2026; later findings are dated separately.

**Scope:** FX reconciliation for India Oilseeds, Grains/Pulses, Rice, Sugar (IS), and J3 (`IN02-FFS`), following the [3 December 2026 development scope decision](./Guidebook_Business.md#2-scope-and-users). TERM reconciliation is separate and is not covered here.

**Status:** Development analysis, not an approved finance control. The original brief does not resolve the Atlas source, Quantum source equivalence, population, matching, tolerance, or final acceptance decisions.

# 2. Guidebook sections

| Document | Contents | Use |
| --- | --- | --- |
| [Business guidebook](./Guidebook_Business.md) | Objective, scope, stakeholders, operating controls, and confirmed/probable/unresolved decisions | Business context and requirements |
| [Data mapping guidebook](./Guidebook_Data_Mapping.md) | Source inventory, business mapping, candidate fields, key risks, and mapping exceptions | Source and field lineage |
| [Design guidebook](./Guidebook_Design.md) | Current PBIP findings, proposed source/standardization/matching design, and Power BI outputs | Development design; not approved rules |
| [Validation guidebook](./Guidebook_Validation.md) | Dated checks, environments, results, and limitations | Reproducible validation |
| [Delivery guidebook](./Guidebook_Delivery.md) | Runbook, validation gates, action register, stakeholder questionnaire, and guardrails | Delivery, testing, and acceptance |

Read only the sections relevant to the task, but cross-check the evidence and unresolved decisions before changing the model or report. Keep one canonical copy of each fact and link to it from other files.

# 3. Evidence and update rules

- **Confirmed:** explicitly supported by the project brief or reproducible in the current project artifacts.
- **Probable:** supported by evidence but requiring validation or formal approval.
- **Unresolved:** conflicting, incomplete, or not evidenced well enough for implementation as a control rule.
- The project brief is consolidated historical evidence, not proof that a source, decision, or implementation is current or approved.
- When sources conflict, preserve both claims and identify the decision owner; do not silently select a source of truth.
- Do not infer definitions, mappings, thresholds, sign conventions, currency conversion, or acceptance criteria.
- Do not request or document credentials or secret-bearing connection strings.
- Update the relevant focused file when evidence changes and preserve the unresolved status until an owner, date, and decision are recorded.

