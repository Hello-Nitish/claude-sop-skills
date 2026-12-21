---
name: migration
description: >-
  Universal Migration & Transition Suite: executes reversible schema/data/API migrations (/migration system),
  imports settings/MCP/skills from Claude Code/Cursor/Codex (/migration agents), and converts legacy
  workflow files to modern skills (/migration workflows).
argument-hint: "[system|agents|workflows] [target]"
---

# 🔄 Universal Migration & Transition Suite

The **Migration** master skill unifies all system, data, agent settings, and workflow migration workflows into a single reversible transition engine.

---

## 🧭 Sub-Commands & Routing

```mermaid
flowchart TD
    M["🔄 /migration\nUniversal Migration Suite"] --> R{"What transition is needed?"}
    
    R -- "Schema / Data / API / Config" --> SYS["/migration system <target>\nReversible Compatibility-Safe Transitions\n(Expand-Migrate-Verify-Contract, Dual-Write, Rollback Proofs)"]
    R -- "Agent Settings / MCP / Prompts" --> AGT["/migration agents <tool>\nImport Settings from External Coding Agents\n(Claude Code, Cursor, Codex, Gemini CLI -> Antigravity/OpenCode)"]
    R -- "Legacy Workflows" --> WF["/migration workflows [scope]\nConvert Deprecated Workflows to Modern Skills\n(Global & Workspace *.md -> SKILL.md with *.md.bak archiving)"]
```

---

## Map

| Section | Load |
|---|---|
| ⚡ Fast-Path Execution Protocols | [references/02-fast-path-execution-protocols.md](references/02-fast-path-execution-protocols.md) |
| ⚡ Quick Reference | [references/03-quick-reference.md](references/03-quick-reference.md) |

Module index (name, use, size): [modules/INDEX.md](modules/INDEX.md)
