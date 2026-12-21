_Part 2 of section: Scripts_

### Parallel task workflow

For independent tasks in the same repository, create a named plan for each and pin each agent host to its own plan:

```bash
# Terminal A: initialize, then use the exact PLAN_ID printed by the script.
./scripts/init-session.sh "Backend Refactor"
export PLAN_ID=2026-09-05-backend-refactor
# Start the agent from this terminal after setting PLAN_ID.

# Terminal B: use the different PLAN_ID printed for this task.
./scripts/init-session.sh "Incident Investigation"
export PLAN_ID=2026-09-05-incident-investigation
# Start the second agent from this terminal.
```

The IDs above are examples; initialization uses today's date and may add a numeric suffix. In PowerShell, set `$env:PLAN_ID` to the printed ID before starting the agent. Setting an environment variable inside an already-running agent's tool subprocess does not change the parent host's hook environment. Use separate worktrees when the host cannot be pinned per task.

`set-active-plan.sh` changes the repository's shared default pointer, so use it for sequential switching. It does not bind concurrent sessions. `PWF_PLAN_ROOT` chooses a project root; add `PLAN_ID` when that root contains several tasks. An `.attached` marker authorizes a session to receive context but does not select its plan. When session isolation is armed and multiple plans exist, the Codex, Hermes, Pi, and standalone hook routes refuse unpinned selection instead of following another session's pointer.

For several agents collaborating on one task, share its `PLAN_ID`, keep one orchestrator as the plan owner, and give workers separate ledgers or files.

### Shared parent directories (v3.9.0)

`PLAN_ID` is a slug resolved against the current directory, so it can only ever name a plan under `$(pwd)/.planning`. When an agent thread runs with its cwd at a shared parent (`/workspace`) while the real work lives in a nested project (`/workspace/project`), the parent's plan is the only one the hooks can see, and it used to be injected on every fire. `PWF_PLAN_ROOT` takes an absolute path and pins resolution to that root regardless of where the cwd sits. A pin that does not resolve stops injection rather than falling back.

When no pin is set, the plan was picked by the `.active_plan` pointer or by the newest plan directory, and a project directly below the root carries its own planning state, the hooks treat that as ambiguous and inject nothing:

```
[planning-with-files] Ambiguous plan: this cwd has an active plan and a nested
project below it has its own (project). Nothing injected. Pin the thread with
PWF_PLAN_ROOT=<absolute path> or PLAN_ID=<slug>.
```

An explicit `PLAN_ID` or `PWF_PLAN_ROOT` can skip that nested-root check. An attachment marker alone cannot. When isolation is armed, several tasks within one root still require `PLAN_ID`. Detection looks one directory deep, so a project nested further down is not detected.
- `scripts/session-catchup.py`: With explicit `--metadata` or `--replay`, reads same-project records from the active host store. OpenCode uses the read-only SQLite store at `${XDG_DATA_HOME:-~/.local/share}/opencode/opencode.db`.
