---
name: project-kt-log
description: >-
  Session knowledge transfer logger: records all changes, current project status, architecture, and future plans in /docs so future AI sessions or models can seamlessly resume.
---

# Project KT Logger (Knowledge Transfer)

Use this skill to log changes, record architecture and current state, and document future roadmaps in the `/docs` folder so that future sessions or any other AI model can seamlessly understand the project context and pick up where you left off.

## When to Use
- At the end of a working session or feature implementation.
- Before handing off work to another tool, session, or developer.
- When explicitly requested with `/project-kt-log` or "log KT", "update knowledge transfer", or "document progress".

## Operating Protocol

All documentation created or updated by this skill **must reside inside the project's `/docs/` folder**.

### 1. Structure of `/docs/` Knowledge Transfer
Ensure the following files are maintained:
- `/docs/KT.md` (or `README_KT.md`): High-level system overview, architecture, core decisions, and domain context.
- `/docs/SESSION_LOG.md`: Detailed chronological log of changes made in the current session.
- `/docs/STATUS_AND_ROADMAP.md`: Current state, where the work stopped, why it stopped, and exact next steps.

---

### 2. Required Sections in Knowledge Transfer

#### A. Architecture & System Overview
- Purpose of the application/service.
- Key components, data flow, external dependencies, and environment configurations.

#### B. Changes Made in This Session
- File-by-file breakdown of added, modified, or deleted files.
- Configuration changes, package installations, database migrations.
- Rationale behind non-obvious engineering decisions.

#### C. Current Status & Handover Point
- **Where we stopped**: The exact state of the codebase.
- **Why we stopped**: E.g., phase complete, waiting for user input, external blocker.
- **Where to resume**: The immediate first task for the next session or model.

#### D. Future Project Plan
- Remaining backlog tasks, features, and refactoring goals.
- Test coverage gaps and deployment prerequisites.

---

## Example Handover Summary Template

```markdown
# Knowledge Transfer (KT) Log — [Date/Time]

## 1. Project Overview & Architecture
[Summary of project scope and architecture]

## 2. Session Changelog
- `path/to/file.py`: Added feature X and error handling.
- `package.json`: Updated dependency Y.

## 3. Current State
- Working features: [...]
- Known issues / In-progress: [...]

## 4. Handover & Next Steps
- Stopped at: [...]
- Reason: [...]
- Immediate next action to execute: [...]
```
