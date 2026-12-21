---
name: sop
description: "Universal SOP v2.0 lifecycle orchestrator: sizes the task (S/M/L/XL), picks a token budget profile, then routes by archetype with rtk, context-mode, checkpoints and rollback (/version-control), multi-agent DAG, craftsmanship (/karpathy, /superpowers, /ponytail), QA, evidence guardrails (/anti-hallucinate), continuity (/project-kt)."
---

# 🌐 Universal SOP (v2.0) — High-Velocity Lifecycle Orchestrator

Domain-agnostic meta-orchestrator unifying planning, context hygiene, coding discipline, cybersecurity, and verification into a **lean, zero-bloat pipeline**. Delegates deep rules lazily to sibling suites (`../<skill>/SKILL.md`).

---

## 🎚️ Step 0A: Size, Budget & Route (decide first, one line)

Pick a size, load only what it allows. Profile names match `/gravitas` (`budget`) and `/multi-agent-basic`.

| Size | Profile | Looks like | Load beyond this file |
| :--- | :--- | :--- | :--- |
| **S** | `eco` | one file or bug, clear ask, easy to undo | the S row in [references/02-step-1-the-6-archetype-fast-paths-classi.md](references/02-step-1-the-6-archetype-fast-paths-classi.md); Step 0 rules below suffice; no helper agents |
| **M** | `balanced` | a few files, clear spec | the archetype's full chain |
| **L** | `deep` | cross-module or unclear spec | M + [references/03-the-4-stage-enterprise-lifecycle-for-com.md](references/03-the-4-stage-enterprise-lifecycle-for-com.md) + plan file + independent verify |
| **XL** | `team` | multi-domain, migration, many files | L + [`/multi-agent-basic`](../multi-agent-basic/SKILL.md) DAG and ledger |

- **Risk raises the tier, never lowers it**: changing secrets, auth or permissions, deleting or migrating data, anything public or irreversible, money.
- **Set the tier once** from the stated scope and keep it; only the escalation rules below can raise it mid-task, never lower it.
- **Escalate only on evidence**: a failed verification at S (two at M and above), work outside the ask, a new requirement.
- **Stop when the done-check passes** (per archetype in the classify table); add no scope.
- **Ledger**, one line in the final message: `Tier M | loaded: sop, 02, surgical-patch | ~6k tok est` (estimate; `/context` shows real use).

---

## ⚡ Step 0: Always-On Token, Context & Restraint Floor

Apply across **ALL archetypes** before touching files or spawning agents: *(These rules hold at every size; the linked skills load per the table above.)*
1. **Quarantine Large Output ([`/context-mode`](../context-mode/SKILL.md) + `rtk`)**: Use `ctx_execute`/`ctx_execute_file` (or `rtk <cmd>` + scratch files when MCP absent) for tests, builds, logs, and browser snapshots (`filename` param). Never flood context.
2. **Minimum Diff & Terse Voice**: Enforce [`/karpathy`](../karpathy/SKILL.md) surgical restraint + [`/ponytail`](../ponytail/SKILL.md) YAGNI; activate [`/caveman`](../caveman/SKILL.md) when terse output is requested. In short: change only what the ask needs, match existing style, add no extras.
3. **Ground Before Mutating**: Inspect real code, package manifests, and `--help` before planning or editing. New modules: match the project's import style and import each once from its entry point.
4. **Evidence Before Claims ([`/anti-hallucinate`](../anti-hallucinate/SKILL.md))**: *NO COMPLETION CLAIMS WITHOUT FRESH TERMINAL EXIT CODE `0` OR PRIMARY EVIDENCE.* Ban *"should work"*, *"probably fixed"*, *"looks good"*. Never exact-retry a failed approach.
5. **Save Points & 1-Prompt Rollback ([`/version-control`](../version-control/SKILL.md))**: Before starting multi-file edits, phases, or refactors on local projects/agent tasks, run `/version-control save "<phase>"` (auto `git init` if untracked). If anything breaks, restore immediately via `/version-control rollback` without losing recovery history.

---

## Map

| Section | Load |
|---|---|
| 🚀 Step 1: The 6 Archetype Fast-Paths (Classify First) | [references/02-step-1-the-6-archetype-fast-paths-classi.md](references/02-step-1-the-6-archetype-fast-paths-classi.md) |
| 🔄 The 4-Stage Enterprise Lifecycle (For Complex Multi-Turn Work) | [references/03-the-4-stage-enterprise-lifecycle-for-com.md](references/03-the-4-stage-enterprise-lifecycle-for-com.md) |
| 📊 Master Modular Routing Directory (all suites) | [references/04-master-modular-routing-directory-all-22.md](references/04-master-modular-routing-directory-all-22.md) |

Module index (name, use, size): [modules/INDEX.md](modules/INDEX.md)
