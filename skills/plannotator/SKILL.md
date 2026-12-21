---
name: plannotator
description: 'Plannotator reference: plan review, code review, annotating files, URLs, folders, and local apps, archived plan decisions, Guided Reviews, and the Plannotator Inbox. Invoke for Plannotator tasks not covered by a specific plannotator-* skill, and before leaving a decision in the Inbox.'
---


# Plannotator CLI Reference

Local browser review layer for agent workflows (plans, diffs, documents). Background and session model: [references/00-overview.md](references/00-overview.md). The `plannotator-review`, `plannotator-annotate`, and `plannotator-last` skills are launchers for the three most common actions.


## If you have a `plannotator` tool, always use it

Check your tools before you run any command below. If you have a tool named `plannotator` (it can be listed with a prefix, for example `mcp__plannotator__plannotator` in Claude Code, and can need to be loaded through tool search before you call it), always call it instead of running `plannotator annotate`, `plannotator review`, or `plannotator last`. This includes approvals: call it with `{ "action": "annotate", "target": "<file>", "gate": true }`, not `--gate --json`.

The tool returns at once. End your turn after you call it and wait: the reviewer's decision arrives later as a message. Do not also run the CLI, poll, or reopen the session.

Use the CLI only when you have no such tool, or for what the tool does not do: `archive`, `guide`, `sessions`, review flags other than `--base` and `--gate`, annotate flags other than `--gate` and `--markdown`, and strict gates that a script checks by exit code (`--require-approval`, `--result-file`). If your tool offers `tailscale`, pass `tailscale: true` instead of `--tailscale`.


## Do not

- Do not run `plannotator annotate`, `review`, or `last` through a shell when you have a `plannotator` tool; call the tool.
- Do not parse or scrape the browser UI's HTML; the CLI's stdout (and the documented HTTP API above) is the whole contract.
- Do not use `--hook` outside a real hook context; use `--json` when you need structured output.
- Do not run bare `plannotator` interactively; it is the hook entry point.
- Do not guess flags. Run `plannotator <command> --help` when unsure; unknown dashed tokens make annotate fail on purpose.
- Do not point `plannotator annotate` at source-code files; code goes through `plannotator review`. Open a `.env` file only when the person asks for that file by name: it may hold secrets.
- Do not start a strict gate (`--require-approval`) unless a human is actually there to review; the session blocks until they act.



## Map

| Section | Load |
| :--- | :--- |
| Map | [references/01-map.md](references/01-map.md) |
