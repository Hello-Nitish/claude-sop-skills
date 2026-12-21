---
name: multi-agent-basic
description: 'Multi-agent DAG and token-managed orchestration: dependency scheduling, adaptive role tiering (Architect, Specialist, Reviewer, Verifier), live TOKEN_MANAGER budget governance, context insulation, 3-strike circuit breaker, and verification barriers. Replaces multi-agent-orchestrator.'
argument-hint: "[plan|run|audit] [goal]"
---

# 🤖 Multi-Agent Orchestration Engine (DAG + Token Manager v2)

Unifies deterministic **DAG Task Scheduling** with continuous **`TOKEN_MANAGER` Budget Governance** (merged from `multi-agent-orchestrator`). Coordinates parallel specialists across Antigravity (`invoke_subagent` / `run_workflow` / `swarm`) without waterfall bloat or context exhaustion.

---

## ⚡ Adaptive Mode Tiering & Fast-Paths

Do **NOT** spawn heavy phases for simple tasks. Pick the smallest tier that fits:

| Command / Mode | When to Use | Active Roles Spawned | Target Overhead |
| :--- | :--- | :--- | :--- |
| **`Fast DAG`** (`2–3` Workers) | Independent parallel modules/files in a clear codebase | Parallel **Domain Specialists** + 1 **Verifier** | Minimal (`~20s`) |
| **`Full Enterprise DAG`** (`/multi-agent run <goal>`) | Multi-domain architecture, migrations, shared schemas | **Architect** + Parallel **Specialists** + **Cross-Domain Reviewer** + **Verifier** + **`TOKEN_MANAGER`** | Full governance |
| **`/multi-agent plan <goal>`** | High-stakes task needing approval before edits | Decomposes DAG Mermaid + Task Contract JSON | Zero code mutation |
| **`/multi-agent audit`** | Inspect active subagents, token budget & barriers | Ledger check + active `manage_subagents` triage | Read-only triage |

---

## 🧠 Continuous `TOKEN_MANAGER` Protocol (Merged Governance)

On all multi-agent runs (`3+` workers), the Coordinator enforces real-time token hygiene:
1. **Agent Naming**: `[ROLE]_[DOMAIN]_[PHASE]` (e.g. `SPECIALIST_AUTH_T1`, `REVIEWER_CROSS_DOMAIN`).
2. **Spawn Justification & Overlap Merge**: Never spawn if an existing worker absorbs it cleanly; if two candidate scopes overlap **>70%**, merge them.
3. **Live Budget Ledger & `TRIM` Directive**: Track `AGENT | TIER | TOKENS | BUDGET | STATUS`. When a worker drifts verbose, issue inline:
   `TRIM → [AGENT_NAME]: [REASON] — reduce output by [N]% or return diff/failing lines only.`
4. **Overflow Escalation**: Dump bulky intermediate payloads into `<Artifact Dir>/scratch/` and pass only file paths.

---

## 👥 Specialized Roles, Task Contract & DAG Flow

```mermaid
flowchart TD
    Coord["👑 Coordinator / Architect\n(DAG Tiering + TOKEN_MANAGER Budget)"] --> Check{"Independent Slices?"}
    Check -->|Tier N Parallel| W1["👷 SPECIALIST_A\n(Isolated Scope/Branch)"]
    Check -->|Tier N Parallel| W2["👷 SPECIALIST_B\n(Isolated Scope/Branch)"]
    W1 -->|Diff / Artifact| Rev["🧐 REVIEWER / CROSS_DOMAIN\n(Interface Conflict & Edge-Case Audit)"]
    W2 -->|Diff / Artifact| Rev
    Rev -->|Pass| Ver["🧪 VERIFIER\n(rtk test / lint / Exit 0 Gate)"]
    Ver -->|Barrier Open| Coord
```

1. **Strict Context Insulation (Task Contract)**: Never pass full parent transcripts to workers. Dispatch only:
```json
{
  "taskId": "task-01-auth-tier1",
  "tier": 1,
  "role": "SPECIALIST_AUTH",
  "allowedPaths": ["src/auth/*", "tests/auth/*"],
  "forbiddenPaths": ["src/payments/*"],
  "inputs": ["docs/auth-spec.md"],
  "acceptanceCriteria": ["rtk npm test -- src/auth/ exits 0"]
}
```
   - Workspace: `"inherit"` for reviewers/verifiers; `"share"` or `"branch"` for concurrent file authors.
2. **Cross-Domain Synthesis**: On shared interfaces/DB changes, spawn `REVIEWER_CROSS_DOMAIN` before verification to catch circular dependencies and schema drift.
3. **3-Strike Circuit Breaker**: *Strike 1* = return exact failing trace for surgical fix; *Strike 2* = try secondary pattern; *Strike 3* = halt worker, save diagnostics, escalate to Coordinator/User (and run [`/version-control rollback`](../version-control/SKILL.md) if restoring pre-wave baseline).
4. **Iron Law Verification Barrier & Save Points**: Run [`/version-control save`](../version-control/SKILL.md) before launching concurrent file-editing waves (pair with `worktree` isolation when helpful). Tier $T_{n+1}$ stays locked until `VERIFIER` confirms fresh terminal **exit code `0`** across all Tier $T_n$ deliverables, followed by an atomic checkpoint tag. Rely on reactive wakeup (no polling loops).
