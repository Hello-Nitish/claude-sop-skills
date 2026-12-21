_Part 3 of section: Autonomous and Gated Modes (v3)_

### Gate decision table

The Stop gate blocks ONLY when all of these hold. Any single failure allows the stop. This is the lesson from issue #178: an incomplete plan is a normal state, not an error, and accidental blocking infuriates users.

1. Mode is gated (the `.mode` file contains `gate`).
2. An `in_progress` phase exists (not merely COMPLETE < TOTAL).
3. `stop_hook_active` is false on the Stop hook stdin (already inside a forced continuation means allow stop).
4. Block count is below the cap (default 20, `PWF_GATE_CAP` to override, reset at init-session). The cap counts blocks within the current phase: a phase that completed since the previous block starts a fresh budget.
5. The progress fingerprint changed since the previous block. It combines completed and in-progress phase counts, `progress.md` lines, and total worker-ledger lines; an unchanged fingerprint allows the stop.

The block reason is a fixed template plus the phase NAME only. Plan body text never enters the reason. Outside gated mode the wording is always advisory, never imperative (PR #180 lesson: imperative text in a `reason` field becomes a continuation command).

### Host capability tiers

The gate mechanism is host-aware. Not every host can hard-block a stop.

| Tier | Hosts | Gate mechanism |
|---|---|---|
| 1: hard block | Claude Code, Codex CLI, OpenAI Codex API, Continue.dev | `{"decision":"block"}` / exit 2 |
| 2: follow-up inject | Cursor, Pi, Kiro, Hermes Agent, OpenCode (native plugin) | agent_end follow-up message + own counter; Hermes answers `pre_verify` with a bounded continuation |
| 3: notify only | Gemini CLI, rest (OpenCode without the plugin) | systemMessage only, no enforcement |

Hosts without a blocking Stop hook still get autonomous mode (low recitation + ledger). They do not get gate enforcement; the gate degrades to a notification. This is documented honestly: the gate is real enforcement only on Tier 1.

### Runaway guards

The gate carries its own guards so a runaway loop cannot run unbounded, independent of any undocumented host behavior:

- Persistent block counter in `.planning/<id>/.stop_blocks`, reset at init-session and restarted by a completed phase. Without the reset, a previous run's count would let the next run stop instantly; without the per-phase restart, the cap becomes a lifetime total that ends a long plan (issue #376).
- Cap (default 20) on consecutive blocks within a phase. At the cap, the gate allows the stop.
- Stall detection: the fingerprint combines completed and in-progress phase counts, `progress.md` lines, and total worker-ledger lines. An unchanged fingerprint means the model is not progressing, so the gate allows the stop.
- `stop_hook_active` and the host block cap are backstops, not the primary guard. The counter and stall detector are deterministic and do not depend on undocumented platform fields.
