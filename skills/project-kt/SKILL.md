---
name: project-kt
description: >-
  Project Knowledge Transfer (KT) suite: handles session continuity across AI agents and developer handoffs.
  Sub-commands: `log` (record session progress, status, architecture, and next steps in /docs) and `pull`
  (ingest /docs KT notes and resume development seamlessly).
argument-hint: "[log|pull]"
---

# 📁 Project Knowledge Transfer (KT) Suite

The **Project KT** skill ensures zero context loss across working sessions, different AI models, and human developer handoffs by reading and writing structured, deterministic project records in `/docs`.

---

## ⚡ Fast-Path Execution Protocols

| Command | Action | SLA / Target Path |
| :--- | :--- | :--- |
| **`/project-kt pull`** | Ingests existing KT notes, Git state, and active task lists to resume development without cold-start questions | < 2 seconds (`/docs/PROJECT_STATUS.md`) |
| **`/project-kt log`** | Records session accomplishments, verified test proofs, and next tasks into standardized schema | Persists to `/docs/PROJECT_STATUS.md` & timestamped log |

---

## 📋 Standardized `PROJECT_STATUS.md` Schema

When executing `/project-kt log`, generate or update `/docs/PROJECT_STATUS.md` following this strict schema:

```markdown
# 🚀 Project Status & Knowledge Transfer

**Last Updated**: YYYY-MM-DDTHH:MM:SSZ  
**Branch / Commit**: `main` @ `<sha>`  
**Rollback Checkpoint**: `ckpt/<phase>` (Restore in 1 prompt via [`/version-control rollback`](../version-control/SKILL.md))  
**Environment**: Production / Development  

---

## 1. System Architecture & Active State
- **Core Stack**: [e.g., TypeScript, Bun, Tailwind CSS v4, SQLite]
- **Active Orchestration / Skills Used**: [e.g., `/sop`, `/superpowers`, `/multi-agent-basic`]
- **Key Modules**:
  - `src/auth`: JWT authentication & session middleware.
  - `src/db`: Migrations up to `004_add_refresh_tokens.sql`.

## 2. Verified Test Baselines (The Iron Law Proof)
- **Last Test Run**: `rtk npm test` -> **42 passed, 0 failed** (Exit code 0).
- **E2E Smoke**: `rtk npx playwright test` -> **8/8 journeys green**.

## 3. Active Invariants (DO NOT BREAK)
- Invariant 1: Auth tokens must expire in 15 minutes; refresh tokens in 7 days.
- Invariant 2: Zero runtime dependencies added without explicit user approval.

## 4. Current Work in Progress & Blockers
- **In Progress**: Implementing password reset flow.
- **Blockers**: None.

## 5. Next Immediate Actionable Tasks
1. [ ] Complete test suite for `POST /auth/reset-password`.
2. [ ] Integrate SendGrid / Resend email adapter.
3. [ ] Run `/security auth` pre-merge audit.
```

---

## 🔄 The 2-Second Fast Resumption Handshake (`/project-kt pull`)

When starting any new session or when `/project-kt pull` is invoked:
1. Check if `/docs/PROJECT_STATUS.md` exists.
2. If found, read Section 1 (Architecture), Section 3 (Invariants), and Section 5 (Next Tasks).
3. Confirm status with the user in one concise sentence:
   > *"Resumed from `/docs/PROJECT_STATUS.md` (Commit: `<sha>`). Last test baseline was green (42 passed). Ready to begin Task 1: [Task Title]."*
4. If missing, offer to initialize `/docs/PROJECT_STATUS.md` via `/project-kt log`.

---

## 📚 Connected Modules

- **[`modules/project-kt-log/SKILL.md`](modules/project-kt-log/SKILL.md)**: Deep dive into snapshot generation and diff archiving.
- **[`modules/project-kt-pull/SKILL.md`](modules/project-kt-pull/SKILL.md)**: Automated context ingestion and environment sanity checks.

Module index (name, use, size): [modules/INDEX.md](modules/INDEX.md)
