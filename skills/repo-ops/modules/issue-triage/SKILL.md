---
name: issue-triage
description: >-
  GitHub issue triage: audit open issues, categorize, detect duplicates via Jaccard similarity,
  cross-reference PRs, assess security/breaking risk, and draft/post validated comments.
  Args: "all" for deep analysis of all issues, issue numbers (e.g. "42 57"), "fr" for French tables (default English).
  NOT for: pull requests (pr-triage, pr-review).
argument-hint: "[all|<issue_numbers>|fr]"
tags: [triage, issues, github, categorize, duplicates, risk]
---

# 🎯 Issue Triage — GitHub Backlog Auditor & Classifier

Automated 3-phase GitHub triage workflow: **Parallel Audit → Opt-In Deep Analysis → Human-Approved Actions**.

**Proactive Trigger**: Suggest when `>10` untriaged open issues exist or issues are stale `>30 days`. See also `/repo-recap` for team summaries.
**Language Rule**: Tables/analysis render in **English** by default (`fr` / `french` arg switches report tables to French). GitHub comments in Phase 3 are **always drafted in English**.

---

## 🚦 Phase 3: Human-Validated Execution Gate

- **Mandatory Preview**: Print EVERY proposed action (`Comment`, `Add Label`, `Close` — skip already-applied labels; never propose closing collaborator issues) and complete draft comment text cleanly in chat BEFORE running mutating `gh` commands.
- Confirm selection via `ask_question` (*All*, per-issue toggle, or *None*).
- Execute approved items using [`references/output-contract.md`](references/output-contract.md) commands (`gh issue comment --body-file -` → `gh issue edit --add-label` → `gh issue close --reason "not planned"`, including duplicate closure in favor of original) and report each confirmed issue/URL.

## Map

| Section | Load |
|---|---|
| ✅ Preconditions | [references/01-preconditions.md](references/01-preconditions.md) |
| 🔍 Phase 1: Parallel Backlog Audit (Always Runs) | [references/02-phase-1-parallel-backlog-audit-always-ru.md](references/02-phase-1-parallel-backlog-audit-always-ru.md) |
| 🧠 Phase 2: Deep Analysis (Opt-In Parallel Subagents) | [references/03-phase-2-deep-analysis-opt-in-parallel-su.md](references/03-phase-2-deep-analysis-opt-in-parallel-su.md) |
