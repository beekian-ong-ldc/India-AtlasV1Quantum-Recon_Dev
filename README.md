# India Atlas V1-Quantum FX Reconciliation

# Table of Contents

- [1. Overview](#1-overview)
- [2. Project contents](#2-project-contents)
- [3. Model Dependency](#3-model-dependency)

# 1. Overview

Development project for the India Atlas V1-Quantum FX reconciliation. Source equivalence, matching rules and production acceptance remain unresolved.

The original `FX trade reconciliation` page is retained. `FX matched comparison` groups existing paired candidates for side-by-side review; `FX unmatched review` shows Quantum above Atlas with shared filters and optional counterpart suggestions. See the [controller page design](./docs/Guidebook_Design.md#24-controller-comparison-pages---10-december-2026).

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

These values match the non-loaded `developer_note` Power Query expression. Version `0.3.0` is a development snapshot with a separate multi-currency trade-candidate view; the legacy P&L is not a validated settlement control. The user set the version; it is not production approval. See [Design](./docs/Guidebook_Design.md) and [Validation](./docs/Guidebook_Validation.md) for implemented scope and limits.
