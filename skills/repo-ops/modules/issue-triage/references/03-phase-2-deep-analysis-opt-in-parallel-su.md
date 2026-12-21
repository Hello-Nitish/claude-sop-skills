## 🧠 Phase 2: Deep Analysis (Opt-In Parallel Subagents)

- If `"all"` or specific IDs (`"42 57"`) were passed, analyze those immediately. Otherwise prompt via `ask_question` with choices: *All*, *Critical Only*, *Duplicates*, *Stale Only*, or *Skip*.
- Launch parallel `invoke_subagent` workers (one per selected issue, passing title, metadata, body, and last **5 comments** max if `>50` exist) using the exact prompt contract in [`references/output-contract.md`](output-contract.md).
- Each worker evaluates: Scope, Missing Info, Risk/Impact, **Effort (`XS..XL`)**, **Priority (`P0..P3`)**, **Recommended Action** (`Accept & Prioritize`, `Request More Info`, `Mark Duplicate (#N)`, `Close (Stale/Out of Scope)`, `Link to Existing PR`), and a constructive English **Draft Comment** styled via [`templates/issue-comment.md`](../templates/issue-comment.md).

---
