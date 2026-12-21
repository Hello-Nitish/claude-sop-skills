## Claude Code Turn-Loop Integration (v2.38.0+)

Claude Code shipped three new turn-loop primitives in May 2026: `/loop` (v2.1.72), `/goal` (v2.1.139), and the `PreCompact` hook event. v2.38.0 wires the planning workflow into all three.

### Install scope: plugin vs skill-only (v2.42.0 clarification)

Not every install path ships every surface in this section. Two distinct install routes exist:

| Install route | What you get | `/plan-goal`, `/plan-loop` available? |
|---|---|---|
| `/plugin marketplace add OthmanAdi/planning-with-files` then `/plugin install` | SKILL.md, scripts, templates, **plus `commands/` folder** | Yes, as `/plan-goal` and `/plan-loop` |
| `npx skills add OthmanAdi/planning-with-files` (or ClawHub) | SKILL.md, scripts, templates only | No, follow the manual fallback below |

Plugin installs register six lifecycle events from `hooks/hooks.json`, including quiet `SessionStart` recovery. Standalone skill installs register the five hooks in this SKILL.md frontmatter only after the skill is invoked for that session, so they have no startup recovery. The `/plan-goal` and `/plan-loop` slash commands live in `commands/` at the repository root and are available from the versioned plugin cache. Skill-only installs land at `~/.claude/skills/planning-with-files/` and do not include `commands/`.

The standalone `scripts/skill-hook.sh` reads the host's JSON session identity. UserPromptSubmit emits plain context; PreToolUse and PostToolUse emit the event's `additionalContext` JSON. The progress reminder fires at most once per turn when a usable session identity and private cache are available, and repeats when those are unavailable. All five events follow the same plan selection and opt-out checks.

Both slash commands carry `disable-model-invocation: true`, so invoke them explicitly. If a command is unavailable on a skill-only install, the manual fallback below produces the same planning-file result.

### PreCompact hook (auto)

Both supported routes register a `PreCompact` hook with matcher `"*"`. It fires for manual and automatic compaction after the relevant hook route is active. With a selected plan, it prints a progress reminder and the recorded `Plan-SHA256` when present. It stays silent without a plan and never blocks compaction.

The current [Claude Code hook reference](https://code.claude.com/docs/en/hooks#precompact-output) describes successful PreCompact stdout as instructions for the compaction summary. This hook does not write planning files or start a separate tool-writing turn, so its reminder does not guarantee that unsaved progress reaches disk. Keep progress current during the task and recover from the selected files after compaction. The recorded digest can be compared with the plan bytes; it does not establish human approval.
