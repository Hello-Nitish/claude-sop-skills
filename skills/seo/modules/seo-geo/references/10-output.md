## Output

Generate `GEO-ANALYSIS.md` with:

1. **GEO Readiness Score: XX/100** (a heuristic checklist score; see the note under GEO Analysis Criteria)
2. **Platform breakdown** (Google AIO, ChatGPT, Perplexity): give a score only for platforms measured with a tool (for example DataForSEO or SE Ranking); otherwise report qualitative readiness and say it was not measured
3. **Search & Entity Grounding Check (WebSearch Proxy) / Live Assistant Visibility Snapshot** (per `references/live-visibility-and-entity.md`): 5-6 real queries (1-2 brand, 2 category/commercial, 2 use-case) logging Appeared?, Domain Cited?, Sources Cited, and Factual Errors verbatim, with a point-in-time disclaimer and a **30-day recheck date** (label WebSearch-only checks as Search & Entity Grounding Check (WebSearch Proxy); reserve Live Assistant Visibility Snapshot for live/paid assistant scrapers)
4. **AI Crawler Access Status** -- report each crawler separately with the
   capability it governs. Training access (`GPTBot`, `Google-Extended`, `CCBot`,
   `ClaudeBot`, `Applebot-Extended`) and search citability (`OAI-SearchBot`,
   `Googlebot`, `PerplexityBot`, `Claude-SearchBot`, `Applebot`) are distinct
   findings and must never be merged into one line.
5. **llms.txt Status** (present, missing, recommendations)
6. **Off-Site Entity Consistency & Brand Mentions** (per `references/live-visibility-and-entity.md`): inspect `sameAs` targets and top brand-search profiles (GitHub, LinkedIn, YouTube, X, GBP, directories, podcasts, Wikipedia/Wikidata) for name-order splits, mismatched facts/counts, and profiles linking away from the canonical domain
7. **Passage-Level Citability** (self-contained answer blocks identified; ~130-170 words is a heuristic, not a Google rule)
8. **Server-Side Rendering Check** (JavaScript dependency analysis)
9. **Top 5 Highest-Impact Changes**
10. **Schema Recommendations** (for AI discoverability)
11. **Content Reformatting Suggestions** (specific passages to rewrite)

---
