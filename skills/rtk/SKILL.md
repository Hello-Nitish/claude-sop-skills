---
name: rtk
description: >
  Rust Token Killer (RTK) CLI token optimizer: transparently condenses shell, test, and build command outputs to save tokens while keeping all signal and errors intact.
  Use when running commands (git, cargo, npm, pnpm, vitest, pytest, ruff, etc.), checking token savings (/rtk, "rtk gain", "token savings"), or optimizing terminal output.
argument-hint: "[command|gain|bypass|discover]"
---

# RTK — Rust Token Killer

Prefix shell commands with `rtk`: `rtk git status`, `rtk cargo test`, `rtk npm run build`, `rtk ls src/`, `rtk vitest`. Keep the prefix inside command chains: `rtk git add . && rtk git commit -m "msg"`. Commands that RTK has no filter for run as-is, so prefixing is always safe.

## Core Rules

1. **Prefix by Default**: Prepend `rtk` to commands that read, test, query, list, or build.
   - `rtk git status` / `rtk git diff` / `rtk git log -n 5`
   - `rtk cargo test` / `rtk cargo check` / `rtk cargo clippy`
   - `rtk npm test` / `rtk pnpm list` / `rtk npx jest`
   - `rtk vitest` / `rtk pytest` / `rtk ruff check`
   - `rtk ls <dir>` / `rtk tree`
2. **Treat Output as Complete**: RTK output is condensed to drop noisy boilerplate while retaining every error, stack trace, warning, and actionable signal. Batch related commands into one call to avoid extra conversational turns.
3. **Bypass when Needed**: If a command output is unusable or raw bytes are strictly needed:
   - Use `rtk bypass <cmd>` (runs unfiltered, output still tracked for metrics)
   - Or set `RTK_DISABLED=1 <cmd>`
4. **Savings & Telemetry**:
   - `rtk gain` / `rtk gain --history`: View total tokens saved, percentage reduction, and breakdown per command.
   - `rtk discover`: Audit recent commands to find opportunities where RTK could have saved tokens.

Module index (name, use, size): [modules/INDEX.md](modules/INDEX.md)
