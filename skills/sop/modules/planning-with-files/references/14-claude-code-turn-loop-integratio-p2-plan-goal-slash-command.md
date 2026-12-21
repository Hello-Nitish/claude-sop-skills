_Part 2 of section: Claude Code Turn-Loop Integration (v2.38.0+)_

### `/plan-goal` slash command

Composes with Claude Code's `/goal`. Derives a goal condition from the active plan and forwards it to `/goal`, so the agent keeps working until the plan file actually reports complete.

```
/plan-goal                                # default: "all phases report Status: complete"
/plan-goal until all tests pass           # appends user clause to default
```

`/plan-goal` does not replace `/goal`. `/goal "anything"` still works.

### `/plan-loop` slash command

Composes with Claude Code's `/loop`. Default 10-minute tick re-reads the planning files, runs `check-complete`, and writes a `progress.md` entry if nothing changed since the last tick.

```
/plan-loop                                # default 10m cadence, default tick prompt
/plan-loop 5m                             # override interval
/plan-loop 15m custom prompt              # override interval + prompt
```

For a "babysit until done" workflow, combine `/plan-loop` (cadence) with `/plan-goal` (termination criterion).

### Manual fallback when `/plan-goal` / `/plan-loop` are unavailable (v2.42.0)

For skill-only installs (no `commands/` folder) or sessions where the slash command refuses to fire, the model can produce the same effect by executing the wrapper steps inline.

For parallel tasks, pin each host with its task's `PLAN_ID` before starting it, or use separate worktrees. Set `PWF_PLAN_ROOT` when the project root differs from the host's working directory. `.planning/.active_plan` is a shared default; switching it does not bind parallel sessions to their tasks.

**Manual `/plan-goal` procedure:**

1. If set, validate `PWF_PLAN_ROOT` as an absolute, existing project root. When `PLAN_ID` is set, use the installed `scripts/resolve-plan-dir.sh` (or `.ps1`) and stop if it returns no directory; the explicit pin was rejected. With `PLAN_ID` unset, first run the resolver with `--check-ambiguity` (`-CheckAmbiguity` in PowerShell); if it returns `PWF_PLAN_AMBIGUOUS_V1`, stop and set a task-specific `PLAN_ID`. Then run the resolver normally and read the selected directory. If it returns no directory and the project root has `task_plan.md`, use the legacy root files; otherwise stop recovery.
2. Read the resolved `task_plan.md`.
3. Compose a goal condition. Default: `"all phases in task_plan.md report Status: complete and check-complete.sh reports ALL PHASES COMPLETE"`. If the user passed additional clauses, append them.
4. Issue Claude Code's native `/goal <condition>` (CC primitive, always available).
5. Confirm to the user: print the condition + active plan ID + remind that `/goal clear` cancels.
6. Refuse if `task_plan.md` does not exist; direct the user to run init first.

**Manual `/plan-loop` procedure:**

1. Parse args: first arg matching `^\d+[smhd]$` is the interval (default `10m`), remaining args are an optional task prompt.
2. Resolve the active plan as above.
3. Compose the loop tick prompt. If user passed a task prompt, use it verbatim. Otherwise use the planning-aware default that re-reads `task_plan.md` and `progress.md`, runs `scripts/check-complete.sh`, and writes a `progress.md` entry if no progress was logged since the last tick.
4. Issue Claude Code's native `/loop <interval> <prompt>` (CC primitive, always available).
5. Confirm to the user: print interval + active plan ID + remind that bare `/loop` runs the built-in maintenance prompt.

Both procedures match what the `commands/plan-goal.md` and `commands/plan-loop.md` files would have fed the model when invoked. The native `/loop` and `/goal` primitives are always available in Claude Code; only the planning-aware wrapper is plugin-scoped.

### `loop.md` template

Claude Code's bare `/loop` reads `.claude/loop.md` (project) or `~/.claude/loop.md` (user). v2.38 ships a planning-aware template at `templates/loop.md`. Install once:

```bash
# Resolve the host-provided installation folder, or set it explicitly.
PWF_SKILL_DIR="${CLAUDE_SKILL_DIR:-${CLAUDE_PLUGIN_ROOT:-$HOME/.claude/skills/planning-with-files}}"
# user-wide
cp "${PWF_SKILL_DIR}/templates/loop.md" ~/.claude/loop.md

# project-specific
cp "${PWF_SKILL_DIR}/templates/loop.md" .claude/loop.md
```

After install, bare `/loop <interval>` runs the planning-aware tick.
