---
name: karpathy
description: >-
  Behavioral guidelines to reduce common LLM coding mistakes based on Andrej Karpathy's principles.
  Enforces Think Before Coding, Simplicity First, Surgical Changes, and Goal-Driven Execution.
  Pairs with /ponytail (minimal diffs) and /superpowers (Red-Green TDD & Iron Law debugging).
---

# ✂️ Karpathy Coding Restraint Guidelines

> **Ecosystem Synergy**: Pair **`/karpathy`** (restraint & surgical scope) with **[`/ponytail`](../ponytail/SKILL.md)** (YAGNI / smallest diff), **[`/superpowers`](../superpowers/SKILL.md)** (Red-Green TDD & systematic root-cause debugging), and **[`/version-control`](../version-control/SKILL.md)** (atomic save-point commits & 1-prompt rollback). *Bias toward caution over speed; for trivial 1-line fixes, execute fast.*

---

## ⚡ 15-Second Pre-Flight Checklist

Before writing or editing a single line of code, clear all 4 checks:
1. **Assumptions Surfaced?** Stated ambiguities/tradeoffs explicitly; didn't guess silently.
2. **Simplest Form Chosen?** Rejected unrequested abstractions, config knobs, or over-engineered wrappers.
3. **Strict Diff Boundaries?** Touch ONLY target files/callers required for the task; leave unrelated formatting/code untouched.
4. **Verifiable Goal Defined?** Converted *"make it work"* into a concrete test/command check (`rtk test`).

---

## 1. Think Before Coding — *Don't assume. Surface tradeoffs.*
- State assumptions explicitly; if uncertain, clarify or inspect files first.
- Present multiple valid interpretations rather than choosing silently.
- Push back if a simpler approach exists or something is confusing.

## 2. Simplicity First — *Minimum code that solves the problem.*
- Zero unrequested features, single-use abstractions, speculative configurability, or handling for impossible scenarios.
- **200-line test**: If you wrote 200 lines when 50 works clearly, rewrite it. *"Would a senior engineer call this overcomplicated?"*

## 3. Surgical Changes — *Touch only what you must.*
- Preserve adjacent comments, docstrings, formatting, and working code. Match repository style.
- Delete unused imports/variables **YOUR** changes orphaned; report (don't delete) pre-existing dead code.
- *The test*: Every modified line traces directly to the user's request.

## 4. Goal-Driven Execution — *Define criteria, loop until verified.*
- Convert tasks to verifiable assertions: *"Add validation"* → *"Write invalid-input tests, run red, pass green."*
- Brief multi-step plan: `1. [Step] → verify: [check]`.
- Detailed good vs. bad patterns: [`references/EXAMPLES.md`](references/EXAMPLES.md).
