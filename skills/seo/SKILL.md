---
name: seo
description: 'SEO analysis for any site or business: full audits, single-page analysis, technical SEO (crawlability, Core Web Vitals with INP), schema, E-E-A-T, images, sitemaps, and GEO for AI Overviews, ChatGPT, Perplexity. Triggers: SEO, audit, schema, sitemap, E-E-A-T, GEO. Hub only; otherwise use the specific seo-* skill.'
user-invocable: true
argument-hint: "[command] [url]"
license: MIT
metadata:
  author: AgriciDaniel
  version: "2.7.1"
  category: seo
---

# SEO: Universal SEO Analysis Skill

**Invocation:** `/seo $ARGUMENTS`, where the first word is the command and the rest is the URL or argument.

**Runtime:** Run bundled Python tools through
`"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run <script.py>`. That is the single
canonical form used by every skill and agent. Claude Code expands
`${CLAUDE_PLUGIN_ROOT}` to the installed plugin directory, so the launcher is
found without any `PATH` entry; the repository ships no top-level `bin/`
directory because hosted marketplaces reject one. Repository users run
`./scripts/claude-seo`; manual installers rewrite the canonical form to
`"$HOME/.claude/skills/seo/scripts/claude-seo"`. Never invoke bundled scripts
with a bare Python interpreter.

Comprehensive SEO analysis across all industries (SaaS, local services,
e-commerce, publishers, agencies). Orchestrates 28 sub-skills (22 core + 1 framework
integration + 5 extension mirrors) and 20 sub-agents. A separate optional Firecrawl
extension is also installable (see "Optional Extensions" below).


## Quality Gates

Read `references/quality-gates.md` for thin content thresholds per page type.
Hard rules:
- WARNING at 30+ location pages (enforce 60%+ unique content)
- HARD STOP at 50+ location pages (require user justification)
- Never recommend HowTo schema (deprecated Sept 2023)
- FAQ schema: Google retired FAQ rich results for ALL sites on May 7, 2026 (no SERP feature anymore; supersedes the Aug 2023 gov/health restriction). Flag existing FAQPage at Info (not Critical); do not claim confirmed AI/LLM citation benefit; do not recommend removal; do not recommend new FAQPage for Google SERP benefit; use QAPage for genuine user Q&A
- All Core Web Vitals references use INP, never FID


## Map

| Section | Load |
|---|---|
| Quick Reference | [references/01-quick-reference.md](references/01-quick-reference.md) |
| Runtime Setup | [references/02-runtime-setup.md](references/02-runtime-setup.md) |
| Orchestration Logic | [references/03-orchestration-logic.md](references/03-orchestration-logic.md) |
| Synthesis Methodology | [references/04-synthesis-methodology.md](references/04-synthesis-methodology.md) |
| Industry Detection | [references/05-industry-detection.md](references/05-industry-detection.md) |
| Community Footer | [references/07-community-footer.md](references/07-community-footer.md) |
| Reference Files | [references/08-reference-files.md](references/08-reference-files.md) |
| Scoring Methodology | [references/09-scoring-methodology.md](references/09-scoring-methodology.md) |
| Sub-Skills | [references/10-sub-skills.md](references/10-sub-skills.md) |
| Subagents | [references/11-subagents.md](references/11-subagents.md) |
| Error Handling | [references/12-error-handling.md](references/12-error-handling.md) |
| Security | [references/13-security.md](references/13-security.md) |

Module index (name, use, size): [modules/INDEX.md](modules/INDEX.md)
