## Orchestration Logic

When the user invokes `/seo audit`, run Stage 0 fetch-once corpus sharing (`{domain}-audit/raw/`) and delegate to subagents in parallel:
1. Capture shared raw corpus under `{domain}-audit/raw/` (homepage render + HTML, `robots.txt`, sitemap discovery, `crawl-summary.json` via `crawl_site.py`, and `keyword-discovery.json` via `keyword_discover.py`) and detect business type (SaaS, local, ecommerce, publisher, agency, other)
2. Spawn core subagents in parallel (passing `output_dir={domain}-audit` so each reuses `raw/` and writes `findings/<name>.md` + `findings/<name>.json`): `seo-technical`, `seo-content`, `seo-schema`, `seo-sitemap`, `seo-performance`, `seo-visual`, `seo-geo`, `seo-agentic`, `seo-sxo`, `seo-cluster`
   - `seo-cluster` always runs in Audit Mode (15-25 row Keyword Opportunity Table with zero-paid-tool WebSearch fallback, PAA/Questions, 2-3 Competitor Snapshot, Content Gap Matrix) on every site, adding hub-and-spoke clustering when blog/pillar signals exist
   - `seo-geo` includes the 5-6 query Search & Entity Grounding Check (WebSearch Proxy) (or Live Assistant Visibility Snapshot when paid scraper data is available), 30-day recheck, and Off-Site Entity Consistency Matrix
3. Spawn `seo-backlinks` for Common Crawl domain-level metrics, adding Moz and Bing data when credentials are detected (`"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run backlinks_auth.py --check`)
4. Spawn conditional subagents when applicable:
   - `seo-google` when Google API credentials detected (`"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run google_auth.py --check`)
   - `seo-matomo` when Matomo credentials detected (`"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run matomo_auth.py --check`)
   - `seo-posthog` when the PostHog MCP `exec` tool is available (`mcp__posthog__exec` or `mcp__PostHog__exec`)
   - `seo-local` when local business detected; plus `seo-maps` when local business detected AND DataForSEO MCP available (`seo-maps` has no MCP tools, so first fetch paid maps data through the seo-dataforseo agent or your own DataForSEO MCP tools within cost guardrails and pass that data in the seo-maps prompt; without it `seo-maps` runs Tier 0 free and must say which tier was used)
   - `seo-ecommerce` when e-commerce detected
   - `seo-drift` when a drift baseline exists (`"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run drift_history.py <url>`)
   - If Firecrawl MCP is available, use `firecrawl_map` to discover all site URLs before analysis
5. Assemble the Ready-to-Paste Fix Kit under `{domain}-audit/fixes/` (verified facts only; list unconfirmed items under `TO CONFIRM`)
6. **Synthesize via the 10-principle framework** (see "Synthesis Methodology" below), walk PERCEIVE -> ANALYZE -> VALIDATE -> ACT before bucketing findings into Critical / High / Medium / Low
7. Write `{domain}-audit/FULL-AUDIT-REPORT.md`, `{domain}-audit/ACTION-PLAN.md` (Quick Wins vs Strategic Investments, Surface, Effort, Unblocks/Depends On, Verify/Falsify, Leading Indicator, 30-Day Recheck), and `{domain}-audit/audit-data.json`, then validate the envelope with `validate_audit_data.py`
8. **Offer A4 PDF and Interactive HTML Workbench**: run `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run google_report.py --type full --data {domain}-audit/audit-data.json --domain <domain> --output-dir {domain}-audit/ --format pdf` (or `--format html` / `--format both` / `--format all` for the interactive HTML workbench with one-click Copy buttons, severity filters, and checklist tracking)

For individual commands, load the relevant sub-skill directly.
After any analysis command completes, offer to generate a PDF or interactive HTML report via `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run google_report.py`.

**Google update history questions** (core, spam, policy, product changes; "is the
spam update finished?"): answer from the bundled primary-source ledger, not from
memory or other copies on disk. Run
`"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run seo_updates.py --kind spam --limit 500 --json`
(or `--since <yyyy-mm>`; add `--unverified` for third-party claims that are not
confirmed). The default `--limit` is 10, so keep the explicit `--limit 500`
whenever the answer needs every matching update; if the JSON reports
`truncated: true`, `total_matching` is the full count and the list is partial.
If the output reports the ledger as stale, check
status.search.google.com before stating that a rollout is complete.
