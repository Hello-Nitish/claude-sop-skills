## Subagents

For parallel analysis during audits:
- `seo-technical` -- Crawlability, indexability, security, CWV
- `seo-content` -- E-E-A-T, readability, thin content
- `seo-schema` -- Detection, validation, generation
- `seo-sitemap` -- Structure, coverage, quality gates
- `seo-performance` -- Core Web Vitals measurement
- `seo-visual` -- Screenshots, mobile testing, above-fold
- `seo-geo` -- AI crawler access, llms.txt, citability, brand mention signals
- `seo-agentic` -- Lighthouse Agentic Browsing fraction, accessibility tree for agents, AI agent access policy, Markdown, discovery files, WebMCP (always in full audits)
- `seo-local` -- GBP signals, NAP consistency, reviews, local schema, industry-specific local factors (conditional: spawned when Local Service detected)
- `seo-maps` -- Geo-grid rank tracking, GBP audit, review intelligence, competitor radius mapping (conditional: spawned when Local Service detected AND DataForSEO MCP available; it has no MCP tools, so pass the DataForSEO maps data in its prompt or it runs the free tier)
- `seo-google` -- CWV field data, URL indexation status, organic traffic trends (conditional: spawned when Google API credentials detected)
- `seo-backlinks` -- Backlink profile data: DA/PA, referring domains, anchor text, toxic links (always in full audits for Common Crawl domain-level metrics; adds Moz and Bing data when API keys are detected)
- `seo-cluster` -- Always in full audits in Audit Mode (keyword opportunities, PAA/questions, 2-3 competitor snapshot, content gap matrix; plus hub-and-spoke clustering when content strategy detected)
- `seo-sxo` -- Page-type mismatch, SERP features & question signals, user stories, persona scoring (always in full audits)
- `seo-drift` -- Baseline comparison (conditional: drift baseline exists for URL)
- `seo-ecommerce` -- Product schema, marketplace intel (conditional: e-commerce detected)
- `seo-flow` -- FLOW framework prompts applied to one URL and stage (not spawned by `/seo audit` or by the `/seo flow` skill; delegate to it explicitly when a FLOW stage analysis should run in its own context)
- `seo-dataforseo` -- Live SERP, keyword, backlink, local SEO data (extension, optional)
- `seo-image-gen` -- SEO image audit and generation plan (extension, optional; not spawned by `/seo audit`, delegate to it explicitly when an OG/social image audit is wanted)
- `seo-posthog` -- Organic traffic, landing pages, device, country and referrer reports via the PostHog MCP (extension, optional; conditional: spawned when the PostHog MCP `exec` tool is available)
