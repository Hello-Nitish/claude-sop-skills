# 📋 Issue Triage — Output Tables, Subagent Prompt & Execution Contract

Load this reference when formatting Phase 1 triage tables, dispatching Phase 2 parallel workers, or executing Phase 3 GitHub actions.

---

## 1. Phase 1: Exact 5-Table Markdown Output Contract

Replace headers with French equivalents ONLY when the `fr`/`french` argument is passed:

```markdown
## Open Issues ({count})

### Critical (Red Risk)
| # | Title | Author | Age | Labels | Action |
| - | ----- | ------ | --- | ------ | ------ |

### Linked to PR
| # | Title | Author | Linked PR(s) | PR Status | Action |
| - | ----- | ------ | ------------ | --------- | ------ |

### Active
| # | Title | Author | Category | Age | Labels | Action |
| - | ----- | ------ | -------- | --- | ------ | ------ |

### Duplicate Candidates
| # | Title | Duplicate of | Similarity | Action |
| - | ----- | ------------ | ---------- | ------ |

### Stale
| # | Title | Author | Last Activity | Action |
| - | ----- | ------ | ------------- | ------ |

### Summary
- Total: {N} open issues
- Critical: {N} (security risk or breaking change)
- Linked to PR: {N}
- Duplicate candidates: {N}
- Stale (>30d): {N} | Very Stale (>90d): {N}
- Unlabeled: {N}
- Quick wins (ready to close or label fast): {list}
```

---

## 2. Phase 2: Subagent Deep Analysis Prompt Contract

Dispatch one `invoke_subagent` per selected issue with:
- Metadata (`createdAt`, `updatedAt`, `labels`), full `body`, up to last `5` comments, linked PRs, duplicate candidate ID, risk color.
- Require the worker to return:
  1. **Scope Assessment** (what is asked; clarity check)
  2. **Missing Information** (repro steps, version, OS/env)
  3. **Risk & Impact** (security, breaking change, affected users)
  4. **Effort Estimate**: `XS (<1h)` / `S (1-4h)` / `M (1-2d)` / `L (3-5d)` / `XL (>1 week)`
  5. **Priority**: `P0 (critical, act now)` / `P1 (high, this sprint)` / `P2 (medium, backlog)` / `P3 (low, someday)`
  6. **Recommended Action**: `Accept & Prioritize` | `Request More Info` | `Mark Duplicate (#N)` | `Close (Stale)` | `Close (Out of Scope)` | `Link to Existing PR`
  7. **Draft Comment** (English, constructive, matching [`../templates/issue-comment.md`](../templates/issue-comment.md)).

---

## 3. Phase 3: Approved `gh` Execution Commands & Rules

- **Comment + Label + Close Order** (run ONLY user-approved items after previewing full drafts):
```bash
gh issue comment {num} --body-file - <<'COMMENT_EOF'
{comment}
COMMENT_EOF

gh issue edit {num} --add-label "{label}"
gh issue close {num} --reason "not planned"
```
- **Edge Rules**:
  - Confirmed duplicate in Phase 2 → post duplicate comment pointing to original + close in favor of original.
  - Collaborator issues → NEVER suggest auto-close for staleness.
  - Existing label matches target → skip `--add-label` and note *"label already applied"*.
  - Clipboard export: Windows (`Set-Clipboard` / `clip.exe`), macOS (`pbcopy`), Linux (`xclip -selection clipboard` / `wl-copy`).
