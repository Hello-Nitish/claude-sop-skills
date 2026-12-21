---
name: superpowers
description: 'Software craftsmanship discipline suite: Socratic design (brainstorming), 4-phase root-cause debugging, anti-sycophantic review intake, Red-Green TDD, the Iron Law verification gate, and git worktrees with branch completion.'
argument-hint: "[debug|review|brainstorm|tdd|verify|branch|fix|feat] [target]"
---

# ⚡ Superpowers — Micro Software Craftsmanship Suite

Governs **micro developer discipline** during implementation, debugging, PR review, and verification — complementing **[`/sop`](../sop/SKILL.md)** (macro lifecycle), **[`/karpathy`](../karpathy/SKILL.md)** (coding restraint), **[`/ponytail`](../ponytail/SKILL.md)** (minimal diffs), and **[`/version-control`](../version-control/SKILL.md)** (save-point commits & 1-prompt rollback).

---

## ⚡ Fast-Path Developer Modes

| Command / Mode | Module Loaded | Discipline & Exit Gate |
| :--- | :--- | :--- |
| **`/superpowers debug`** | [`systematic-debugging`](modules/systematic-debugging/SKILL.md) | 4 Phases: Reproduce → Isolate → Falsifiable Hypothesis → Minimal Patch (+ `condition-based-waiting` / `find-polluter.sh`) |
| **`/superpowers tdd`** | [`test-driven-development`](modules/test-driven-development/SKILL.md) | **Red** (failing test first) → **Green** (minimal code) → **Refactor** (with `/karpathy` restraint) |
| **`/superpowers review`** | [`receiving-code-review`](modules/receiving-code-review/SKILL.md) | Anti-Sycophancy 6-Step: Read → Restate → Verify in Code → Evaluate YAGNI → Technical Reply → Patch |
| **`/superpowers brainstorm`** | [`brainstorming`](modules/brainstorming/SKILL.md) | Socratic design: ask 1 question at a time, contrast 2–3 architectural trade-offs before coding |
| **`/superpowers verify`** | [`verification-before-completion`](modules/verification-before-completion/SKILL.md) | **The Iron Law**: Identify → Run fresh command → Read raw output → Verify exit `0` → Claim |
| **`/superpowers branch`** | [`using-git-worktrees`](modules/using-git-worktrees/SKILL.md) · [`finishing-a-development-branch`](modules/finishing-a-development-branch/SKILL.md) | Isolated worktree creation, [`/version-control save`](../version-control/SKILL.md) checkpoints, and verified PR/merge (or 1-prompt `rollback`) |

---

## 🛡️ The 5 Non-Negotiable Craftsmanship Invariants

1. **Socratic Before Coding**: Contrast 2–3 distinct approaches & blast radii on non-trivial designs before locking an architecture.
2. **Root Cause Before Patch**: Zero trial-and-error guessing. Reproduce cleanly and trace root cause before editing.
3. **Failing Test Before Code**: Never claim a test proves code you wrote without watching that test fail first (or verify invariant).
4. **Technical Rigor Over Sycophancy**: Ban performative apologies (*"You're totally right!"*). Evaluate reviews empirically against repo reality and push back when suggestions break invariants or YAGNI.
5. **Fresh Evidence Before Completion**: **NO COMPLETION CLAIMS WITHOUT LIVE TERMINAL EXIT CODE `0` OBSERVED IN THIS TURN** (paired with `rtk` / [`/testing quick`](../testing/SKILL.md)). Ban *"should work"*, *"probably fixed"*, *"looks good"*.

Module index (name, use, size): [modules/INDEX.md](modules/INDEX.md)
