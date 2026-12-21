## Workflow (in this order)

Every step in full: `references/workflow.md`.

**One ordinary edit is one call.** A writing tool reads its input itself, refuses what it cannot do
(the message says what to change) and verifies what it wrote: run it with `--json-brief` (`--json` for the probe or commands) and report from
its document (`wrote`, its first line, says the length and any miss against what was asked; `verified`). For a cut, resize, pad,
rotation, speed, format or sound change, do not probe first, plan with `--dry-run`, re-probe, run
`check.py` or `look.py`, or read `--help` when the table has the command. Steps 1, 3, 5, 6 and 8 are
for a delivery (a platform, a template, three or more steps), a job of minutes or one that
overwrites, and an edit that changes what the picture shows (text, graphics, a crop around a
subject, colour, a transition).

0. **Environment, only on failure:** after `kind: missing_tool` or an ffmpeg error, run
   `scripts/_contract.py doctor` and report what is missing. Never start with it;
   `contract --json` is for planners.
1. **Probe what you plan from** (`probe.py`); plan from real numbers, never assumptions.
2. **Prefer lossless:** no re-encode when a cut, remux or audio-only change suffices.
3. **Plan with `--dry-run --json`, then run.** Trust `--json` numbers, not the summary line.
4. **Chain:** colour → cut → join → silence → fit → caption/overlay → sync → audio → loudness → export.
   A delivery request is one `render.py --template`; three or more steps: a `render.py` project.
5. **Check** with `check.py OUTPUT --platform X --expect-identity S:M` (the writer's `output_identity`):
   fix format rows; fix duration, aspect, fps or loudness only when the request implies it. Mention WARNs.
   A `basis: guidance` WARN (length, size) is the table's upload limit: the uploader checks the current one.
6. **Verify** from the writer's `--json` probe or `probe.py`: exit 0 and the requested numbers, or it failed.
7. **Keep originals:** never overwrite a source; `--overwrite` only for this job's files or ones the user
   asked to replace.
8. **Look** after any picture change: `look.py OUTPUT --tiles 3x2`, view the PNG, name it in `Look:`;
   flag judgement issues in one line. No vision: say the pixels were not inspected.

