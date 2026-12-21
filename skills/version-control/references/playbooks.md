# Git Workflow, Branching, Debugging & Semantic Versioning Playbooks

Complete reference guide adapted from [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills/blob/main/skills/git-workflow-and-versioning/SKILL.md).

---

## 1. Core Principles & Atomic Commits

- **Trunk-Based Development (Recommended)**: Keep `main` always deployable. Work in short-lived branches (`1–3 days` max). Prefer feature flags over long-lived diverging branches; release branches are acceptable for stabilization.
- **Commit Early, Commit Often**: Each verified increment gets its own save-point commit (`Implement slice → Test → Verify → Commit → Next slice`).
- **Keep Concerns Separate**: Never mix formatting, refactoring, and new features into one commit. Split commits/PRs over `~1000` lines; target `~100–300` lines per logical commit.
- **Conventional Message Format**: Explain **why**, not just what (`feat|fix|refactor|test|docs|chore: <short description>`).

---

## 2. Branching & Parallel AI Agent Worktrees

### Standard Branch Naming
- `feature/<short-description>` (e.g., `feature/task-creation`)
- `fix/<short-description>` (e.g., `fix/duplicate-tasks`)
- `chore/<short-description>` · `refactor/<short-description>`

### Isolated Worktrees for Concurrent Agents
```bash
# Run parallel agents on separate branches without branch-switching collisions
git worktree add ../project-feature-a feature/task-creation
git worktree add ../project-feature-b feature/user-settings

# Clean up once merged
git worktree remove ../project-feature-a
```
If one agent experiment fails, delete the worktree cleanly — `main` and sibling worktrees stay untouched.

---

## 3. Pre-Commit Hygiene & Generated Files

Before every save-point commit:
```bash
git diff --staged
git diff --staged -i -G'password|secret|api_key|token' --name-only   # Verify zero secrets
rtk npm test && rtk npm run lint && npx tsc --noEmit               # Language-appropriate checks
```

### Standard `.gitignore` Baseline
Ensure projects exclude: `node_modules/`, `dist/`, `.next/`, `build/`, `.env`, `.env.local`, `*.pem`, `__pycache__/`, `.venv/`. Commit deterministic lockfiles (`package-lock.json`) and DB migrations only.

### Git Hooks Automation (`package.json`)
```json
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md}": ["prettier --write"]
  }
}
```

---

## 4. Using Git for Debugging

```bash
# Binary search to isolate the exact breaking commit
git bisect start
git bisect bad HEAD
git bisect good <known-good-commit>

# Recent history, path diffs, line blame, and message search
git log --oneline -20
git diff HEAD~5..HEAD -- src/
git blame src/services/task.ts
git log --grep="validation" --oneline
```

---

## 5. Semantic Versioning & Release Contract

- **`MAJOR.MINOR.PATCH`**:
  - `MAJOR`: Breaking change (when unsure — Hyrum's Law — treat observable behavior changes as breaking).
  - `MINOR`: Backward-compatible new functionality.
  - `PATCH`: Backward-compatible bug fix.
- **Tag as Source of Truth**:
  ```bash
  git tag -a v1.4.0 -m "Release 1.4.0"
  git push origin v1.4.0
  ```
  Derive versions from tags rather than hand-editing version constants out of sync.
- **Human-Readable Changelog (`Keep a Changelog`)**:
  Write curated impact entries with the change (not dumped `git log` noise), grouped by `Added / Changed / Fixed / Deprecated / Removed / Security`:
  ```markdown
  ## [1.4.0] - 2026-11-28
  ### Added
  - Bulk task import via CSV
  ### Fixed
  - Timezone drift in recurring due dates
  ### Deprecated
  - `GET /v1/tasks/all` — use paginated `GET /v1/tasks` (removal in 2.0)
  ```

---

## 6. Common Rationalizations vs Reality

| Rationalization | Reality |
| :--- | :--- |
| *"I'll commit when the feature is done"* | Giant commits are impossible to review, debug, or revert. Save each slice. |
| *"Messages don't matter"* | Future devs & AI agents rely on messages to understand why code exists. |
| *"I don't need a .gitignore"* | Until `.env` production secrets leak into commit history. Set up first. |
| *"It's just a small fix, bump patch"* | If consumers observe behavior changes, it is a MAJOR break regardless of diff size. |
| *"Changelog is just raw commit log"* | Raw commits bury user impact; maintain curated entries grouped by change type. |

---

## 7. Red Flags & Verification Checklists

**Red Flags**: Accumulating large uncommitted diffs · Vague commits (`"fix"`, `"misc"`) · Mixing formatting with features · Missing `.gitignore` / leaking `.env` · Force-pushing shared branches · Unannotated releases.

**Commit Gate**: `[ ]` One logical change · `[ ]` Explains *why* · `[ ]` Tests green · `[ ]` Zero secrets in diff · `[ ]` `.gitignore` present.  
**Release Gate**: `[ ]` SemVer bump matches impact · `[ ]` Annotated `vX.Y.Z` tag matches version · `[ ]` Curated `CHANGELOG.md` entry added.
