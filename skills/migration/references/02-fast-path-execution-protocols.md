## ⚡ Fast-Path Execution Protocols

### 1. `/migration system [schema|data|api|config]` — Reversible System Transitions
* **Engine**: [`modules/system/SKILL.md`](../modules/system/SKILL.md)
* **Scope**: Database schema migrations, data backfills, API version upgrades, protocol transitions, config restructuring, and major dependency upgrades.
* **Core Invariant**: Every transition must be reversible with explicit forward and rollback paths. Always tag a pre-migration save point via [`/version-control save "pre-migration"`](../../version-control/SKILL.md) before Phase 1 so the local repo/config can revert in 1 prompt (`/version-control rollback`).
* **The Expand-Migrate-Verify-Contract (EMVC) Lifecycle**:
  1. **Phase 1: Expand**: Add new columns/endpoints/types alongside old ones; support dual-read and dual-write.
  2. **Phase 2: Migrate**: Backfill existing data idempotently with observable progress, bounded chunks, and transaction boundaries.
  3. **Phase 3: Verify**: Validate that old and new paths yield bit-for-bit identical results under test/shadow load via [`/testing quick`](../../testing/SKILL.md) and [`/security fast`](../../security/SKILL.md).
  4. **Phase 4: Contract**: Switch reads to the new path; deprecate and remove old schema *only* after explicit human authorization. Never perform destructive contraction implicitly.
* **Mandatory Rollback Proof Gate**: Before applying any schema or structural migration, author and verify the down/rollback script (`down.sql` or rollback migration) in a clean test environment.

---

### 2. `/migration agents [claude|cursor|codex|gemini]` — Agent Settings & MCP Importer
* **Engine**: [`modules/agent-settings/SKILL.md`](../modules/agent-settings/SKILL.md)
* **Scope**: Discovers, transforms, and bundles MCP servers, skills, prompts, slash commands, custom subagents, and instruction rules from other AI coding tools into a clean, reversible Antigravity plugin (`migrated-settings`).
* **Source Matrix**:
  * **Claude Code**: `~/.claude.json` (MCP), `~/.claude/skills/`, `~/.claude/commands/`, `~/.claude/agents/`, `~/.claude/CLAUDE.md`.
  * **Codex**: `~/.codex/config.toml` (MCP), `~/.codex/skills/`, `~/.codex/prompts/`, `~/.codex/AGENTS.md`.
  * **Cursor**: `~/.cursor/mcp.json`, `<workspace>/.cursor/rules/*.mdc`.
  * **Gemini CLI**: `~/.gemini/settings.json`, `~/.gemini/commands/**/*.toml`, `~/.gemini/GEMINI.md`.
* **Guardrails**:
  * Never write anything before user confirmation.
  * Never modify or delete the source files of the other agents.
  * Never output secret API keys or auth headers in chat.

---

### 3. `/migration workflows [global|workspace]` — Workflow to Skill Converter
* **Engine**: [`modules/workflows/SKILL.md`](../modules/workflows/SKILL.md)
* **Scope**: Autonomously upgrades deprecated `.agents/workflows/*.md`, `~/.gemini/config/workflows/*.md`, and `workflows.json` into modern `SKILL.md` format.
* **Safety Protocols**:
  * **Overwrite Protection**: Never overwrites existing `SKILL.md` files (preserves user customizations).
  * **Safe Archiving**: Renames migrated workflow files to `*.md.bak` instead of deleting them.
  * **Manifest Cleanup**: Removes migrated entries from `workflows.json`.

---
