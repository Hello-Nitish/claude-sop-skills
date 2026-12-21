---
name: seo-geo
description: >
  Audit and improve content for AI Overviews and answer engines, including
  citability, entity clarity, crawler access, brand signals, and passage
  structure. Use when the user asks about AI Overviews, AI Mode, ChatGPT,
  Perplexity or Gemini citations, GEO, or AI search visibility.
user-invocable: true
argument-hint: "[url]"
license: MIT
metadata:
  author: AgriciDaniel
  version: "2.7.1"
  category: seo
---

# AI Search / GEO Optimization (May 2026)

## Critical Insight: Brand Mentions > Backlinks

**In Ahrefs' study of 75,000 brands, brand mentions correlated about 3x more strongly with AI visibility than backlinks did.**
(Published 2025-12-12; it follows Ahrefs' May 2025 AI Overviews study. This is a correlation across brands, not evidence that adding mentions causes citations.)

| Signal | Correlation with AI Citations |
|--------|------------------------------|
| YouTube mentions | ~0.737 (strongest) |
| Reddit mentions | High |
| Wikipedia presence | High |
| LinkedIn presence | Moderate |
| Domain Rating (backlinks) | ~0.266 (weak) |

**Only 11% of domains** are cited by both ChatGPT and Google AI Overviews for the same query, so platform-specific optimization is essential.

---

## GEO Analysis Criteria (Updated)

The category weights below (25/20/15/20/20) are this skill's own heuristic for prioritizing a checklist, not a measured model. Never present the resulting score as a predicted citation rate.

### 1. Citability Score (25%)

**Self-contained answer blocks** are easy for AI systems to quote. Third-party
studies suggest roughly 130-170 words; this is a readability heuristic, not a
Google requirement (Google's AI optimization guide says you do not need to chunk
content for AI). And **~44% of AI
citations come from the first 30% of a page** (SE Ranking study), front-load
your most citable, self-contained answer rather than burying it below the fold.

**Strong signals:**
- Clear, quotable sentences with specific facts/statistics
- Self-contained answer blocks (can be extracted without context)
- Direct answer in first 40-60 words of section
- Claims attributed with specific sources
- Definitions following "X is..." or "X refers to..." patterns
- Unique data points not found elsewhere

**Weak signals:**
- Vague, general statements
- Opinion without evidence
- Buried conclusions
- No specific data points

### 2. Structural Readability (20%)

Third-party studies report that **most AI Overview citations come from top-10 ranking pages** (figures around 92%), with a large share from below position 5. The source is not recorded here and the figures were not re-verified; quote them only with a source.

**Strong signals:**
- Clean H1->H2->H3 heading hierarchy
- Question-based headings (matches query patterns)
- Short paragraphs (2-4 sentences)
- Tables for comparative data
- Ordered/unordered lists for step-by-step or multi-item content
- FAQ sections with clear Q&A format

**Weak signals:**
- Wall of text with no structure
- Inconsistent heading hierarchy
- No lists or tables
- Information buried in paragraphs

### 3. Multi-Modal Content (15%)

Multi-modal content can support selection in AI answers (third-party claims only; no primary source gives a figure).

**Check for:**
- Text + relevant images
- Video content (embedded or linked)
- Infographics and charts
- Interactive elements (calculators, tools)
- Structured data supporting media

### 4. Authority & Brand Signals (20%)

**Strong signals:**
- Author byline with credentials
- Publication date and last-updated date
- **Recency**: in SE Ranking's 1.3M-citation study, content updated within 3 months was cited about 3x more often. That is a correlation; no AI search system documents a staleness cutoff. Refresh pages whose facts, prices or screenshots have changed rather than on a fixed clock.
- Citations to primary sources (studies, official docs, data)
- Organization credentials and affiliations
- Expert quotes with attribution
- Entity presence in Wikipedia, Wikidata
- Mentions on Reddit, YouTube, LinkedIn

**Weak signals:**
- Anonymous authorship
- No dates
- No sources cited
- No brand presence across platforms

### 5. Technical Accessibility (20%)

**Many AI crawlers fetch raw HTML without running JavaScript** (for example GPTBot and PerplexityBot in public tests), while Googlebot renders JavaScript and feeds AI Overviews and AI Mode. Server-side rendering keeps content visible to all of them.

**Check for:**
- Server-side rendering (SSR) vs client-only content
- AI crawler access in robots.txt
- llms.txt presence (reported for completeness; it carries **no weight** in this score, see `references/llmstxt-evidence.md`)
- RSL 1.0 licensing terms

---

## RSL 1.0 (Really Simple Licensing)

New standard (December 2025) for machine-readable AI licensing terms.

**Backed by:** Reddit, Yahoo, Medium, Quora, Cloudflare, Akamai, Creative Commons

**Check for:** RSL implementation and appropriate licensing terms.

---

## Google Update Correlation

For AI Overviews or AI Mode visibility changes, check the dated product and
core-update entries first:
`"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run seo_updates.py --kind product --kind core --limit 0 --json`.
`--limit 0` lists every match (the default stops at the 10 newest and sets
`truncated`). Treat a stale ledger (`freshness.stale`) as incomplete.

## Quick Wins

1. Add "What is [topic]?" definition in first 60 words
2. Create self-contained answer blocks (about 130-170 words is a common heuristic)
3. Add question-based H2/H3 headings
4. Include specific statistics with sources
5. Add publication/update dates
6. Implement Person schema for authors
7. Allow key AI crawlers in robots.txt

## Medium Effort

1. Create `/llms.txt` file (optional: ignored by Google Search; may help other AI crawlers)
2. Add author bio with credentials + Wikipedia/LinkedIn links
3. Ensure server-side rendering for key content
4. Build entity presence on Reddit, YouTube
5. Add comparison tables with data
6. Implement FAQ sections (structured, not schema for commercial sites)

## High Impact

1. Create original research/surveys (unique citability)
2. Build Wikipedia presence for brand/key people
3. Establish YouTube channel with content mentions
4. Implement comprehensive entity linking (sameAs across platforms)
5. Develop unique tools or calculators

## DataForSEO Integration (Optional)

If DataForSEO MCP tools are available, use `ai_optimization_chat_gpt_scraper` to check what ChatGPT web search returns for target queries (real GEO visibility check) and `ai_opt_llm_ment_search` with `ai_opt_llm_ment_top_domains` for LLM mention tracking across AI platforms.

## FLOW Framework Integration

For prompt-guided AI content optimization, use `/seo flow optimize <url>`, FLOW's 21 optimize-stage prompts complement GEO's citability and structure analysis with evidence-led AI prompts.

## Map (load only what the task needs)

| Section | File | ~tokens |
|---|---|---|
| Primary Source: Google's AI Optimization Guide | [references/01-primary-source-google-s-ai-optim.md](references/01-primary-source-google-s-ai-optim.md) | 251 |
| Key Statistics | [references/02-key-statistics.md](references/02-key-statistics.md) | 269 |
| AI Crawler Detection | [references/05-ai-crawler-detection.md](references/05-ai-crawler-detection.md) | 1588 |
| llms.txt Standard | [references/06-llms-txt-standard.md](references/06-llms-txt-standard.md) | 319 |
| Platform-Specific Optimization | [references/08-platform-specific-optimization.md](references/08-platform-specific-optimization.md) | 1091 |
| Output | [references/10-output.md](references/10-output.md) | 500 |
| Error Handling | [references/15-error-handling.md](references/15-error-handling.md) | 180 |
| Security | [references/17-security.md](references/17-security.md) | 219 |
