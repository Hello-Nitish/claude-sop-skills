---
name: version-control
description: 'Local version control and agentic save points: phase and task checkpoints, atomic commits, secret and test checks, semantic versions, 1-prompt instant rollback. Triggers: version control, save point, checkpoint, rollback, switch back to previous version, revert last phase, undo changes, git tag. NOT for: releasing to a remote or CI (ship).'
argument-hint: "[init|save|rollback|status|worktree|release|bisect] [label|version]"
---

# 🕒 Version Control — Save-Point & 1-Prompt Rollback Engine

Adapted from [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills/blob/main/skills/git-workflow-and-versioning/SKILL.md) and hardened for **local projects & local agentic AI tasks**. Treat commits and `ckpt/*` tags as instant save points so any broken phase, failed refactor, or buggy release can be rolled back with **one prompt** without losing recovery history.

---

## ⚡ Fast-Path Commands & Triggers

| Command / Natural Prompt | Action Executed | Safety Guarantee |
| :--- | :--- | :--- |
| **`/version-control init`** | Initialize Git (`git init -b main`), create `.gitignore`, commit baseline `ckpt/init` | Zero data touched; excludes `.env`, secrets, build artifacts |
| **`/version-control save [label]`** | Run secret diff grep + tests (`rtk`), create atomic commit + tag `ckpt/<label>` | Tests pass & zero secrets staged before tagging |
| **`/version-control rollback [target]`**<br>*"switch back to previous version"* / *"revert phase"* | Save broken state to `recovery/*` branch, restore target commit/`ckpt/*`/`v*` tag, verify tests | **100% reversible**: never silently deletes current failed state |
| **`/version-control status`** | List recent `ckpt/*` save points, `v*` release tags, and `git status -sb` | Read-only overview of switchable versions |
| **`/version-control worktree <branch>`** | Create isolated directory (`git worktree add`) for parallel subagent tasks | Zero cross-agent branch interference |
| **`/version-control release [major\|minor\|patch]`** | Bump SemVer, update `CHANGELOG.md` by impact, create annotated `git tag -a vX.Y.Z` | Matches breaking/additive/fix contract |
| **`/version-control bisect`** | Binary search faulty commit (`git bisect start/bad/good`) | Pinpoints exact breaking commit automatically |

---

## 📋 Post-Change Scope Summary (Enforced After Edits)

After non-trivial code changes, report:
```
CHANGES MADE:      - <file>: <atomic change>
SAVED CHECKPOINT:  - Commit <sha> | Tag: ckpt/<label>
DIDN'T TOUCH:      - <adjacent file left untouched for scope discipline>
POTENTIAL CONCERNS:- <tradeoff / rollback target if issues arise>
```

---

## Map

| Section | Load |
|---|---|
| 🛡️ Protocol 1: Agentic Save-Point Loop (Maintain Versions Per Phase) | [references/02-protocol-1-agentic-save-point-loop-maint.md](references/02-protocol-1-agentic-save-point-loop-maint.md) |
| ⏪ Protocol 2: 1-Prompt Instant Rollback (Zero-Loss Restore) | [references/03-protocol-2-1-prompt-instant-rollback-zer.md](references/03-protocol-2-1-prompt-instant-rollback-zer.md) |
| 📚 Deep Git & Versioning Playbooks (`references/playbooks.md`) | [references/05-deep-git-versioning-playbooks-references.md](references/05-deep-git-versioning-playbooks-references.md) |
