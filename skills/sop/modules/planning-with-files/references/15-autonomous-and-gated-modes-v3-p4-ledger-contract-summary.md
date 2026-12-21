_Part 4 of section: Autonomous and Gated Modes (v3)_

### Ledger contract summary

In autonomous and gated mode the raw `progress.md` tail injection is replaced by a synthesized summary from `scripts/ledger-summary.sh`. The summary reports tick count, phase complete/total, the in_progress phase heading, and the last event type per agent. No free text from disk reaches the model context, and the block carries no timestamps, so it is KV-cache stable by construction.

The machine ledger lives at `.planning/<id>/ledger-<agent>.jsonl`, append-only, one JSON object per line. Workers append to their own ledger; the orchestrator owns `task_plan.md`. The gate's stall detector compares phase counts, `progress.md` lines, and total worker-ledger lines rather than file mtimes. See `scripts/ledger-append.sh` and `scripts/ledger-summary.sh`.

### Trying it

```bash
# autonomous: low recitation + default-on attestation + ledger summary
sh scripts/init-session.sh --autonomous "Long Research Run"

# gated: autonomous behavior plus the completion gate
sh scripts/init-session.sh --gated "Build Pipeline"
```
