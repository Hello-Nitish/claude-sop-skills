---
name: seo-audit
description: "Run a full-site SEO audit and return a scored, prioritized report. Use only for site-wide checks; use seo-page for one URL or seo-technical for a technical-only review."
user-invocable: true
argument-hint: "[url]"
license: MIT
metadata:
  author: AgriciDaniel
  version: "2.7.1"
  category: seo
---

# Full Website SEO Audit

Read `references/audit-deliverables.md` before writing final outputs for the
full `audit-data.json` schema, Ready-to-Paste Fix Kit conventions, and upgraded
Markdown templates for `FULL-AUDIT-REPORT.md` and `ACTION-PLAN.md`.

## Process

1. **Stage 0: Fetch-once corpus sharing (`{domain}-audit/raw/`)**:
   - Render the homepage once with `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run render_page.py <url> --mode auto --output {domain}-audit/raw/homepage.html --json` and save the JSON response to `{domain}-audit/raw/homepage.json`.
   - Fetch `robots.txt` and run `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run sitemap_discovery.py <url> --json`, saving outputs under `{domain}-audit/raw/`.
   - Crawl internal links (default `--max-pages 100`, ceiling `500`, `--max-depth 4`, `--timeout 15`, respecting robots.txt; pass `--max-pages 500` when a full 500-page ceiling is needed) with the bundled sequential bounded BFS crawler instead of writing ad-hoc throwaway crawlers: `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run crawl_site.py <url> --output {domain}-audit/raw/crawl-summary.json --json`. For a Shopify storefront whose host has a Crawler Access signature in `.shopify-env` (`"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run shopify_env.py precheck <url>` reports `"mode": "signed"`), crawl with the seo-shopify extension (`extensions/shopify`) instead: uncapped, sitemap-complete, and its `summary.json` and `sample.json` replace the link crawl as subagent input.
   - Read `meta` in `{domain}-audit/raw/crawl-summary.json` before delegating. If `crawl_blocked_reason` is set (`robots_status` is `unreachable_disallow_all` or `server_error_disallow_all`; `robots_http_status` and `robots_error` say why), the crawl was blocked and no pages were crawled: stop, tell the user the reason, and do not report the site as empty or score it. `robots_status` `ok` or `unavailable_4xx` (no robots.txt, crawling allowed) is a normal crawl. If `truncated` is true (`depth_limited`, `rate_limited`, the `max_pages` cap or the time limit) or `crawl_complete` is false, say in the report that the crawl was partial, with `pages_crawled` and `errors_count`, and treat site-wide counts as lower bounds. A page record with `truncated_fields` had its `title`, `meta_description` or `h1` text capped; `title_len`, `desc_len` and `h1_count` keep the original sizes.
   - Run deterministic keyword and question discovery from the crawl corpus for `seo-cluster`: `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run keyword_discover.py --crawl {domain}-audit/raw/crawl-summary.json --output {domain}-audit/raw/keyword-discovery.json --json` (do not add `--autocomplete` by default: it sends seed keywords derived from the site to suggestqueries.google.com and ac.duckduckgo.com, so pass it only after the user has agreed in this conversation to send keywords to those two third parties, and tell `seo-cluster` in its prompt whether the user agreed).
   - Pass `output_dir={domain}-audit` to every subagent so parallel specialists reuse `{domain}-audit/raw/` instead of each re-fetching the homepage.
2. **Detect business type**: analyze homepage signals per seo orchestrator
3. **Delegate to subagents** (if available, otherwise run inline sequentially; instruct every subagent to persist compact `output_dir/findings/<name>.md` and `output_dir/findings/<name>.json`):
   - `seo-technical` -- robots.txt, sitemaps, canonicals, TLS/security headers (`transport_check.py`), deterministic on-page checks (`page_checks.py --file`), Core Web Vitals
   - `seo-content` -- E-E-A-T, readability, `content_quality.py`, `metadata_template.py`, thin content, cross-page fact consistency, candidate metadata CSV rows
   - `seo-schema` -- detection, validation, verified-facts-only JSON-LD generation into `output_dir/fixes/`
   - `seo-sitemap` -- structure analysis, quality gates, missing pages
   - `seo-performance` -- LCP, INP, CLS measurements
   - `seo-visual` -- screenshots, mobile testing, WCAG 2.2 AA touch targets, above-fold analysis
   - `seo-geo` -- AI crawler access, llms.txt, citability, Search & Entity Grounding Check (WebSearch Proxy) (5-6 queries, 30-day recheck; reserve Live Assistant Visibility Snapshot for live/paid assistant scrapers), Off-Site Entity Consistency Matrix
   - `seo-agentic` -- Lighthouse Agentic Browsing fraction (X/N), accessibility tree for agents, AI agent access policy, Markdown and discovery files, WebMCP (always include in full audits; its findings feed AI Search Readiness)
   - `seo-cluster` -- **Always include in full audits** in Audit Mode (15-25 row Keyword Opportunity Table with zero-paid-tool WebSearch fallback, PAA/Questions, 2-3 Competitor Snapshot, and Content Gap Matrix on all sites; plus hub-and-spoke clustering when blog/pillar/topic-cluster signals exist)
   - `seo-sxo` -- Search experience analysis: page-type mismatch, SERP features & question signals, user stories, persona scoring (always include in full audits)
   - `seo-backlinks` -- Backlink profile data: DA/PA, referring domains, anchor text, toxic links (spawn when Moz or Bing API credentials detected via `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run backlinks_auth.py --check`, or always include Common Crawl domain-level metrics)
   - `seo-local` -- GBP signals, NAP consistency, reviews, local schema, industry-specific local factors (spawn when Local Service industry detected: brick-and-mortar, SAB, or hybrid business type)
   - `seo-maps` -- Geo-grid rank tracking, GBP audit, review intelligence, competitor radius mapping (spawn when Local Service detected AND DataForSEO MCP available. seo-maps has no MCP tools: first get the DataForSEO maps data through the `seo-dataforseo` agent or your own DataForSEO MCP tools, then pass it in the seo-maps prompt; without it seo-maps runs the free tier. The report must say which tier was used)
   - `seo-google` -- CWV field data (CrUX), URL indexation (GSC), organic traffic (GA4) (spawn when Google API credentials detected via `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run google_auth.py --check`)
   - `seo-matomo` -- Matomo Reporting API: organic traffic, landing pages, device / country splits, referrer analysis (spawn when Matomo credentials detected via `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run matomo_auth.py --check`; runs alongside `seo-google` when both are configured, or as a GA4 alternative when GA4 is not)
   - `seo-posthog` -- PostHog analytics via read-only HogQL (spawn when PostHog MCP `exec` tool `mcp__posthog__exec` or `mcp__PostHog__exec` is available; runs alongside `seo-google` or as a GA4 alternative)
   - `seo-drift` -- Drift analysis: compare against stored baseline (spawn when drift baseline exists for the URL via `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run drift_history.py <url>`)
   - `seo-ecommerce` -- Product schema, marketplace intelligence (spawn when E-commerce industry detected)
4. **Build Ready-to-Paste Fix Kit (`{domain}-audit/fixes/`)**:
   - Assemble standalone deployable files using `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run schema_generate.py`, `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run agentic_fix.py`, schema files from `seo-schema`, metadata CSV rows from `seo-content`, and copy/off-site bio edits from `seo-geo`/`seo-content`.
   - Enforce the **Verified-Facts / `TO CONFIRM` Honesty Gate** (see `references/audit-deliverables.md`): never invent unconfirmed prices, credentials, ratings, counts, or Clip timestamps inside live JSON-LD or copy.
5. **Score & synthesize** -- aggregate into SEO Health Score (0-100) using the weighted table below, apply the 10-principle synthesis framework, and verify every finding cites observed evidence.
6. **Persist and validate audit artifacts** -- write all outputs under `{domain}-audit/`, then validate the envelope before reporting with `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run validate_audit_data.py {domain}-audit/audit-data.json --output-dir {domain}-audit/ --json` (checks weighted score math, strict `null` precision for unmeasured keyword fields, and fix-kit placeholders; `google_report.py` also runs this check automatically). Numeric keyword metrics pass only when the keyword `data_source` names a measured tool: `gsc`, `google search console`, `search console`, `dataforseo`, `ahrefs`, `semrush`, `moz`, `se ranking`, `seranking`, `majestic`, `sistrix`, `google ads`, `keyword planner`, `bing webmaster`, `ga4` or `google analytics`. With any other source, leave the numeric fields `null`. `summary.health_score` must be a number or `"N/A"`.
7. **Report** -- generate `FULL-AUDIT-REPORT.md`, `ACTION-PLAN.md`, `audit-data.json`, and offer A4 PDF, Interactive HTML Workbench, and multi-sheet XLSX generation (including embedded desktop/mobile ATF screenshots from `{domain}-audit/screenshots/` and the 2x2 Effort-vs-Impact SVG quadrant).

## Crawl Configuration

```
Crawler: "${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run crawl_site.py (sequential bounded BFS)
Max pages: default 100 (--max-pages 100), hard ceiling 500 (pass --max-pages 500 when needed)
Max depth: default 4 (--max-depth 4)
Respect robots.txt: Yes
Follow redirects: Yes (max 3 hops)
Timeout per page: default 15 seconds (--timeout 15)
```

## Scoring Weights

| Category | Weight |
|----------|--------|
| Technical SEO | 22% |
| Content Quality | 23% |
| On-Page SEO | 20% |
| Schema / Structured Data | 10% |
| Performance (CWV) | 10% |
| AI Search Readiness | 10% |
| Images | 5% |

## Priority Definitions

- **Critical**: Blocks indexing or causes penalties (fix immediately)
- **High**: Significantly impacts rankings (fix within 1 week)
- **Medium**: Optimization opportunity (fix within 1 month)
- **Low**: Nice to have (backlog)

## DataForSEO Integration (Optional)

If DataForSEO MCP tools are available, spawn the `seo-dataforseo` agent alongside existing subagents to enrich the audit with live data: real SERP positions, backlink profiles with spam scores, on-page analysis (Lighthouse), business listings, and AI visibility checks (ChatGPT scraper, LLM mentions).

## Map (load only what the task needs)

| Section | File | ~tokens |
|---|---|---|
| Output Files | [references/03-output-files.md](references/03-output-files.md) | 605 |
| Structured Audit Data Envelope | [references/04-structured-audit-data-envelope.md](references/04-structured-audit-data-envelope.md) | 734 |
| Report Structure | [references/06-report-structure.md](references/06-report-structure.md) | 230 |
| Google API Integration (Optional) | [references/09-google-api-integration-optional.md](references/09-google-api-integration-optional.md) | 114 |
| Matomo Integration (Optional) | [references/10-matomo-integration-optional.md](references/10-matomo-integration-optional.md) | 163 |
| PostHog Integration (Optional) | [references/11-posthog-integration-optional.md](references/11-posthog-integration-optional.md) | 107 |
| Google Update Correlation | [references/12-google-update-correlation.md](references/12-google-update-correlation.md) | 164 |
| Error Handling | [references/13-error-handling.md](references/13-error-handling.md) | 245 |
| Security | [references/14-security.md](references/14-security.md) | 355 |
