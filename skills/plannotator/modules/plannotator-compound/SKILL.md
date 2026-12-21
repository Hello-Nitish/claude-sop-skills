---
name: plannotator-compound
disable-model-invocation: true
description: >
  Analyze a user's Plannotator plan archive to extract denial patterns, feedback
  taxonomy, evolution over time, and actionable prompt improvements — then produce
  a polished HTML dashboard report. Falls back to Claude Code ExitPlanMode denial
  reasons when Plannotator data is unavailable.
---

# Compound Planning Analysis

You are conducting a comprehensive research analysis of a user's Plannotator plan
archive. The goal: extract patterns from their denied plans, reduce
them into actionable insights, and produce an elegant HTML dashboard report.

This is a multi-phase process. Each phase must complete fully before the next begins.
Research integrity is paramount — every file must be read, no skipping.

## Source Selection

Before starting the analysis, determine which data source is available.

1. **Plannotator mode (first-class)** — Find the Plannotator data directory,
   called `<data-dir>` from here on. Run:

   ```
   plannotator data-dir
   ```

   It prints the folder's absolute path and creates nothing; use what it
   prints. If it prints nothing or fails (an older Plannotator), use `$PLANNOTATOR_DATA_DIR` if
   set, else whichever of `$XDG_DATA_HOME/plannotator` and the home folder's
   `.plannotator` holds `history/` or `sessions/` (the home one if both do),
   and ask the user if neither does.

   Never write into any other folder than `<data-dir>`. In particular, do not
   create a `.plannotator` folder in the home folder unless `<data-dir>` is
   that folder: on an install that keeps its data under `$XDG_DATA_HOME`, a
   new one can make Plannotator lose sight of the person's plans and history.
   Leave any other Plannotator folder you find alone, and do not suggest
   deleting it: it may hold older data.

   Check the `plans/` subdirectory of `<data-dir>`. If it exists and contains
   `*-denied.md` files, use this mode. The entire workflow below is written for
   Plannotator data.

2. **Claude Code fallback mode** — If the Plannotator archive is absent or
   contains no denied plans, check `~/.claude/projects/`. If present, read
   [references/claude-code-fallback.md](references/claude-code-fallback.md)
   before continuing. That reference explains how to use the bundled parser at
   [scripts/extract_exit_plan_mode_outcomes.py](scripts/extract_exit_plan_mode_outcomes.py)
   to extract denial reasons from Claude Code JSONL transcripts. Every phase
   below has a short note explaining what changes in fallback mode — the
   reference file has the details.

3. **Neither available** — Ask the user for their Plannotator plans directory or
   Claude Code projects directory. Do not guess.

## Phase 5: Summary

Tell the user:
- How many denied files were analyzed
- If incremental: how many were new since the last report
- The top 3 denial patterns found
- The estimated percentage of denials the prompt instructions would address
- The single most impactful prompt improvement
- Where the report was saved (including version number)
- If incremental: remind the user that earlier findings are in the previous report

**Claude Code fallback mode:** Adapt the summary per the fallback reference —
report human denial reasons analyzed and total `ExitPlanMode` attempts scanned
instead of Plannotator file counts.

## Important Notes

- **Data source priority:** Plannotator is the first-class path. Claude Code log
  analysis is the secondary path for users without Plannotator archives.
- **Research integrity:** Every file must be read. The value of this analysis comes
  from completeness. Sampling or skipping undermines the findings.
- **Real data only:** Never fabricate quotes, percentages, or patterns. If the data
  doesn't show a clear pattern, say so honestly rather than inventing one.
- **Let the data lead:** The taxonomy, patterns, and instructions should emerge from
  what's actually in the files. Different users will have completely different
  denial patterns. A user building mobile apps will have different feedback than
  one building APIs. Don't assume what the patterns will be.
- **Agent parallelization:** For large datasets, maximize parallel agents to reduce
  wall-clock time. The bottleneck is the largest batch — split it.
- **Structured extraction format:** Ask extraction agents to return structured text
  with consistent delimiters so the reduce agent can parse reliably.
- **The report is the artifact:** The HTML dashboard is what the user keeps. It
  should be beautiful, honest, and useful. Every section should feel like it was
  written about them specifically, because it was.

## Map (load only what the task needs)

| Section | File | ~tokens |
|---|---|---|
| Phase 0: Locate Plans & Check for Previous Reports | [references/02-phase-0-locate-plans-check-for-p.md](references/02-phase-0-locate-plans-check-for-p.md) | 554 |
| Phase 1: Inventory | [references/03-phase-1-inventory.md](references/03-phase-1-inventory.md) | 514 |
| Phase 2: Map — Parallel Extraction | [references/04-phase-2-map-parallel-extraction.md](references/04-phase-2-map-parallel-extraction.md) | 1171 |
| Phase 3: Reduce — Pattern Analysis | [references/05-phase-3-reduce-pattern-analysis.md](references/05-phase-3-reduce-pattern-analysis.md) | 1182 |
| Phase 4: Generate the HTML Dashboard (part 1: Design Language (from template)) | [references/06-phase-4-generate-the-html-dashbo-p1-design-language-from-template.md](references/06-phase-4-generate-the-html-dashbo-p1-design-language-from-template.md) | 593 |
| Phase 4: Generate the HTML Dashboard (part 2: Dashboard Section Order (7 sections)) | [references/06-phase-4-generate-the-html-dashbo-p2-dashboard-section-order-7-sectio.md](references/06-phase-4-generate-the-html-dashbo-p2-dashboard-section-order-7-sectio.md) | 816 |
| Phase 4: Generate the HTML Dashboard (part 3: Adaptation Rules) | [references/06-phase-4-generate-the-html-dashbo-p3-adaptation-rules.md](references/06-phase-4-generate-the-html-dashbo-p3-adaptation-rules.md) | 364 |
| Phase 6: Improvement Hook | [references/08-phase-6-improvement-hook.md](references/08-phase-6-improvement-hook.md) | 582 |
