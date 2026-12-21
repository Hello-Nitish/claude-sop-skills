---
name: project-kt-pull
description: >-
  Session resume and KT ingestion: inspects /docs for log files, KT documents, and architecture notes to resume development seamlessly from where a previous session or AI tool left off.
---

# Project KT Ingestion & Session Resume

Use this skill whenever starting work on an existing project where prior sessions or other AI tools have logged their progress and architecture in the `/docs` folder.

## When to Use
- When resuming work on an ongoing project.
- When the user asks to "read KT", "pull KT", "check /docs", or says "pick up where we left off".
- Explicitly via `/project-kt-pull`.

---

## Operating Procedure

### Step 1: Scan `/docs` Directory
Examine the project root's `/docs/` folder for all handover documentation:
- Look for `KT.md`, `README_KT.md`, `SESSION_LOG.md`, `STATUS_AND_ROADMAP.md`, or any `.txt`, `.md`, or `.log` files in `/docs`.
- Check for changelogs, architecture diagrams, and task checklists.

### Step 2: Extract Critical Context
From the discovered files, extract and summarize:
1. **Architecture & Scope**: The overall system design, frameworks used, and data structures.
2. **Prior Changes**: What features, fixes, or configurations were completed by previous tools.
3. **Handover Point**:
   - Exactly **where** the previous tool stopped.
   - **Why** work paused (e.g. milestones reached, pending requirements).
   - Any known bugs, blockers, or warnings left behind.
4. **Target Roadmap**: What tasks were planned for the immediate next phase.

### Step 3: Verify Codebase State
- Confirm that the actual code on disk matches what the KT documents describe.
- Check git status and recent commits if version controlled.
- Run tests or check build status if applicable.

### Step 4: Propose Resume Plan
Present a crisp synthesis to the user:
- Acknowledge current system state.
- Outline the immediate next task indicated in the KT docs.
- Request user confirmation or proceed directly with execution.
