# migration modules

One row per module: open the entry file only after picking the row. Tokens are for the entry file only; its `references/` load on demand.

| Module | Use for | ~tokens | Entry |
|---|---|---|---|
| `agent-settings` | Migrates the user's MCP servers, skills, slash commands, subagents, and instruction files from other coding agents (Claude Code... | ~2619 | [SKILL.md](agent-settings/SKILL.md) |
| `system` | >- Implement reversible, compatibility-safe system transitions: database schemas, data backfills, API version upgrades, protoco... | ~506 | [SKILL.md](system/SKILL.md) |
| `workflows` | Automatically migrate legacy workflows to modern skills across global and workspace configurations. Scans for existing workflow... | ~1509 | [SKILL.md](workflows/SKILL.md) |
