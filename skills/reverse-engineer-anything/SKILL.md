---
name: reverse-engineer-anything
description: Reverse engineer native, managed, Electron/JavaScript, packaged, firmware, and browser targets with REA. Use shipped-artifact or requested runtime evidence to explain features, compare versions, decompile code, or guide a reconstruction. Skip REA for ordinary source-repository architecture analysis.
metadata:
  version: "45"
---

# 🔬 REA — Reverse Engineer Anything (Fast Dispatch Router)

Use REA when claims depend on a shipped binary/package, decompilation, passive runtime evidence, or behavior not visible in source. **Skip REA for ordinary source-repository analysis.**

---

## 📋 Step 3: Summary-First Evidence & Verification Rules

1. **Work Summary-First (`parent_evidence_id`)**: Request `detail: "summary"`, then inspect retained pages with `inspect_analysis_view` or `export_evidence_bundle` if transport-truncated (`resource_constraint`). Never parse truncated tool previews as complete JSON.
2. **Never Imply Dynamic Observation from Static Data**: Explicitly separate **Observations** (with `Evidence ID`), **Inferences**, and **Unknowns / Coverage Limits**.
3. **Staged Broader Investigations**: Checklist of questions → check existing REA session/DB first → start narrow → corroborate across config + resources + static + (if requested) runtime → maintain concise finding ledger → `close_binary` when done.

## Map

| Section | Load |
|---|---|
| ⚡ Step 1: Connect Only When Needed | [references/01-step-1-connect-only-when-needed.md](references/01-step-1-connect-only-when-needed.md) |
| 🧭 Step 2: Fast Target-to-Tool Lookup Matrix | [references/02-step-2-fast-target-to-tool-lookup-matrix.md](references/02-step-2-fast-target-to-tool-lookup-matrix.md) |
| 📚 Deep Reference Guides (Load One as Needed) | [references/04-deep-reference-guides-load-one-as-needed.md](references/04-deep-reference-guides-load-one-as-needed.md) |
