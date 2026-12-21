## Workflow

### Phase 0 — Preconditions & Repo Context

```bash
git rev-parse --is-inside-work-tree
gh auth status
REPO=$(gh repo view --json nameWithOwner -q .nameWithOwner)
echo "Active repo: $REPO"
```

If the `triage` argument is passed, run `/pr-triage` first and use its quick wins list as the review sequence. Otherwise, construct the list directly.

---

### Phase 1 — Build PR Sequence

```bash
gh pr list --state open --limit 200 \
  --json number,title,author,additions,deletions,changedFiles,mergeable,mergeStateStatus,isDraft,statusCheckRollup,reviewDecision,body \
  | jq 'sort_by(.additions + .deletions)'
```

**Size Classification**:

| Size | Criteria | Sequence |
|---|---|---|
| **XS** | < 30 lines, 1 file | First |
| **S** | 30–100 lines, 1–3 files | Next |
| **M** | 100–200 lines, non-trivial logic | Follow-up |
| **L** | > 200 lines | Last or dedicated review |
| **XL** | > 500 lines | Defer to dedicated session |

**Filters**:
- Exclude draft PRs
- Exclude internal maintainer PRs if they follow a separate workflow
- If `from:<num>` is passed, resume starting from that PR number

---

### Phase 2 — Review Loop (One PR at a Time)

#### Step A — State Check (BEFORE reading the diff)

```bash
# 1. Mergeable status, CI rollup, and review decision
gh pr view <num> --json mergeable,mergeStateStatus,statusCheckRollup,reviewDecision

# 2. Existing reviews
gh api "repos/${REPO}/pulls/<num>/reviews" \
  --jq '.[] | {author: .user.login, state: .state, body: .body}'

# 3. Inline comments
gh api "repos/${REPO}/pulls/<num>/comments" \
  --jq '.[] | {author: .user.login, body: .body, path: .path, line: .line}'
```

**Quick State Routing**:

| State | Action |
|---|---|
| **MERGEABLE + CI clean + no CHANGES_REQUESTED** | → Proceed to read diff |
| **CONFLICTING** | → Draft rebase comment, skip diff |
| **CLA unsigned** | → Draft CLA reminder comment, skip diff |
| **CHANGES_REQUESTED by maintainer** | → Skip unless user requests override |
| **Draft** | → Skip silently |

#### Step B — Read Full Diff & Context

```bash
gh pr diff <num>
```

If the diff touches complex core logic, security paths, or critical algorithms, read the source file in context using `read_file` to evaluate real impact.

#### Step C — Structured Analysis (/superpowers Standards)

Apply `/superpowers` code review principles:
- **Anti-Sycophancy**: Don't rubber-stamp; verify that claims in the PR description are actually backed by code changes.
- **Edge Cases & Failure Paths**: Check error boundaries, null/empty states, and unexpected inputs.
- **Test Verification**: Confirm tests were added or updated to cover modified code.
- **Backward Compatibility**: Ensure no breaking API contracts or unexpected schema shifts.

Present the PR to the user in this mandatory format:

```text
**PR #<num>** — https://github.com/<REPO>/pull/<num>
**Author**: <login> | **Size**: <XS/S/M/L> (+<add> -<del>, <N> files) | **CI**: <pass/fail> | **Mergeable**: <clean/conflict>

**Summary**: [2-4 sentences: problem solved, files touched, logic modified, tests added]
**Review Verdict**: [Honest assessment: clean / needs changes / critical flaws detected]

Merge #<num>? (ok / skip / comment / close)
```

#### Step D — Await Explicit Confirmation

**NEVER MERGE WITHOUT EXPLICIT USER CONFIRMATION.**
- `ok` / `go` / `merge` → Proceed to merge
- `skip` / `next` → Advance to next PR without action
- `comment` → Post user-approved comment
- `close` → Close PR with explanation

#### Step E — Merge Execution (If Confirmed)

```bash
gh pr merge <num> --merge --squash
```

Verify that merging did not cause subsequent PRs to become conflicting (especially files like `CHANGELOG.md` or central registries).

---

### Phase 3 — Blocked PR Comments

For PRs with merge conflicts or unsigned CLAs, draft a polite, direct comment in English.
Provide clear, actionable resolution steps without bot-like filler.

---

### Phase 4 — Session Recap

Summarize all actions taken:

```markdown
## PR Review Session Recap — YYYY-MM-DD
| PR | Title | Action | Reason |
|:---|:---|:---|:---|
| #12 | Fix typo | Merged ✓ | Clean XS fix |
| #15 | Add feature | Skipped | CHANGES_REQUESTED |
| #18 | Update docs | Commented | Merge conflict |
```
