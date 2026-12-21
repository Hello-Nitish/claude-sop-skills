---
name: seo-cluster
description: >
  Cluster keywords by SERP overlap and design hub-and-spoke content architecture
  with internal links. Use for planning; `/seo cluster execute` then writes the
  posts with claude-blog's blog-write skill when it is installed, or content
  briefs when it is not.
user-invocable: true
argument-hint: "<seed-keyword or url>"
license: MIT
metadata:
  author: AgriciDaniel
  original_author: "Lutfiya Miller (Pro Hub Challenge Winner)"
  version: "2.7.1"
  category: seo
---

# Semantic Topic Clustering

SERP-overlap-driven keyword clustering for content architecture. Groups keywords
by how Google actually ranks them (shared top-10 results), not by text similarity.
Designs hub-and-spoke content clusters with internal link matrices and generates
interactive cluster map visualizations.

**Scripts:** Located at the plugin root `scripts/` directory.

---

## Quick Reference

| Command | What it does |
|---------|-------------|
| `/seo cluster plan <seed-keyword>` | Full planning workflow: expand, cluster, architect, visualize |
| `/seo cluster plan --from strategy` | Import from existing `/seo plan` output |
| `/seo cluster execute` | Execute plan: create content via claude-blog or output briefs |
| `/seo cluster map` | Regenerate the interactive cluster visualization |

---

## Audit Mode (Keyword Opportunities, PAA & Competitor Gap Pass)

When invoked during `/seo audit` (even for sites without a blog), run a bounded
Audit Mode pass instead of an O(N^2) pairwise SERP overlap matrix:

1. **Reuse local corpus & deterministic discovery:** Read `{domain}-audit/raw/crawl-summary.json`
   (plus homepage render and sitemap discovery) and `{domain}-audit/raw/keyword-discovery.json`
   (or run `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run keyword_discover.py --crawl {domain}-audit/raw/crawl-summary.json --json`)
   to infer core offerings, brand terms, seed topics, and existing URLs.
2. **Query cap:** Spend at most **8-12 WebSearch calls** total (unless paid
   DataForSEO data is explicitly provided by the orchestrator).
3. **Keyword Opportunity Table (15-25 rows):** Emit `keyword`, `cluster`,
   `intent`, `est_difficulty`, `opportunity`, `search_volume`, `difficulty_score`,
   `current_position`, `current_ranking`, `serp_features`, `recommended_action`,
   and `target_url`. Under zero-paid-tool WebSearch fallback, set `search_volume`,
   `difficulty_score`, and `current_position` strictly to `null` (never
   `"unmeasured (WebSearch)"` or invented numbers) and infer qualitative
   `est_difficulty` and `opportunity` from top-10 SERP competition.
4. **PAA & Question Queries:** Extract live People Also Ask questions when visible;
   when WebSearch snippets hide Google PAA boxes, run a question-mining fallback
   ("how/what/why/vs/pricing" queries + forum titles + `keyword_discover.py`) and
   label the fallback explicitly. Tag each question with `source_type`
   (`"live_serp_paa" | "autocomplete_or_forum" | "inferred_question"`),
   `answered_on_site`, and `target_url`.
5. **2-3 Competitor Snapshot & Content Gap Matrix:** Identify 2-3 organic SERP
   competitors from the category queries, compare them side by side across key
   dimensions, and output prioritized content gaps (`topic`, `gap_type`,
   `funnel_stage`, `why_it_matters`, `recommended_format`, `priority`, `effort`).
6. **Hub/spoke add-on:** Add pillar/spoke and internal-link recommendations only
   when blog, docs, or multi-topic content signals exist.

---

## Map Regeneration

When `/seo cluster map` is invoked:

1. Read `cluster-plan.json` from the current directory
2. Scan output directory and update post statuses (planned vs written)
3. Regenerate `cluster-map.html` with updated statuses
4. Report: posts written vs planned, link completion percentage

---

## FLOW Framework Integration

For prompt-guided keyword research and gap analysis, use `/seo flow find [url|topic]`: FLOW's 5 find-stage prompts complement the SERP-overlap clustering methodology with structured discovery prompts.

## Map (load only what the task needs)

| Section | File | ~tokens |
|---|---|---|
| Planning Workflow (part 1: Step 1: Seed Keyword Expansion) | [references/03-planning-workflow-p1-step-1-seed-keyword-expansion.md](references/03-planning-workflow-p1-step-1-seed-keyword-expansion.md) | 558 |
| Planning Workflow (part 2: Step 3: Intent Classification) | [references/03-planning-workflow-p2-step-3-intent-classification.md](references/03-planning-workflow-p2-step-3-intent-classification.md) | 704 |
| Planning Workflow (part 3: Step 6: Interactive Cluster Map) | [references/03-planning-workflow-p3-step-6-interactive-cluster-map.md](references/03-planning-workflow-p3-step-6-interactive-cluster-map.md) | 250 |
| Strategy Import | [references/04-strategy-import.md](references/04-strategy-import.md) | 179 |
| Execution Workflow | [references/05-execution-workflow.md](references/05-execution-workflow.md) | 474 |
| Cluster Scorecard | [references/06-cluster-scorecard.md](references/06-cluster-scorecard.md) | 183 |
| Output Files | [references/08-output-files.md](references/08-output-files.md) | 107 |
| Cross-Skill Integration | [references/09-cross-skill-integration.md](references/09-cross-skill-integration.md) | 144 |
| Error Handling | [references/10-error-handling.md](references/10-error-handling.md) | 297 |
| Security | [references/11-security.md](references/11-security.md) | 272 |
