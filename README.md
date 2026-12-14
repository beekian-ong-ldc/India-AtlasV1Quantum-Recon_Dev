# India Atlas V1-Quantum FX Reconciliation

# Table of Contents

- [1. Overview](#1-overview)
- [2. Project contents](#2-project-contents)
- [3. Model Dependency](#3-model-dependency)

# 1. Overview

Development project for the India Atlas V1-Quantum FX reconciliation. Source equivalence, matching rules and production acceptance remain unresolved.

The original `FX trade reconciliation` page is retained. `FX matched comparison` groups existing paired candidates for side-by-side review; `FX unmatched review` shows Quantum above Atlas with shared filters and optional counterpart suggestions. See the [controller page design](./docs/Guidebook_Design.md#24-controller-comparison-pages---10-december-2026).

The former `P&L` tab is now `P&L (USD)`: monthly 2026 USD/INR P&L for Quantum and Atlas, realised for matured months and MTM for open ones. Atlas is valued with Quantum's monthly rates, a development rule that is not finance-approved. Aggregate differences have no pass/fail tolerance. See the [USD P&L design](./docs/Guidebook_Design.md#26-usd-pl-page---14-december-2026).

# 2. Project contents

- [Guidebook hub](./docs/India_Atlas_V1_Quantum_FX_Recon_Guidebook.md)
- [India semantic project](./India_Atlas_V1_Quantum_Recon_Semantic.pbip)
- [Earlier reconciliation project](./Atlas%20vs%20Quantum%20Reconciliation%20-%20Atlas%20v1.pbip)

# 3. Model Dependency

| Property | Value |
| --- | --- |
| Model name | `India_Atlas_V1_Quantum_Recon_Semantic` |
| Model version | `0.3.0` |
| Trace note | Use developer_note to identify the model name and version; verify the tested release before deployment. |

These values match the non-loaded `developer_note` Power Query expression. Version `0.3.0` remains the user-set development snapshot, not production approval. The `P&L (USD)` page is a development comparison, not a settled-P&L control; see [Design](./docs/Guidebook_Design.md) and [Validation](./docs/Guidebook_Validation.md) for implemented scope and limits.
