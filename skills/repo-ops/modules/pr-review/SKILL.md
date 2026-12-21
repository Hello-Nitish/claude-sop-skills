---
name: pr-review
description: 'Batch review open pull requests from XS to L: checks conflicts, CLA, and CI, reads the full diff, and presents a summary with recommendations. Never merges without explicit confirmation. Args: triage, from:<num>, fr (French; default English). NOT for: quick audit/triage of PRs (pr-triage).'
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Write
  - AskUserQuestion
tags: [review, pr, github, code-review, superpowers]
---

# PR Review

Batch review pull requests systematically — from simplest to most complex, one by one, with explicit user validation before any merge action.

---

## Map

| Section | Load |
|---|---|
| When to Use | [references/01-when-to-use.md](references/01-when-to-use.md) |
| Language | [references/02-language.md](references/02-language.md) |
| Workflow | [references/03-workflow.md](references/03-workflow.md) |
