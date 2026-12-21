## Sub-Skills

This skill orchestrates 28 specialized sub-skills (22 core + 1 framework integration + 5 extension mirrors; `seo` is the 29th skill in `skills/`):

1. **seo-audit** - Full website audit with parallel subagents
2. **seo-page** - Deep single-page analysis
3. **seo-technical** - Technical SEO (9 categories)
4. **seo-content** - E-E-A-T and content quality
5. **seo-content-brief** - Content brief generation
6. **seo-schema** - Schema markup detection, validation, and generation
7. **seo-images** - Image optimization
8. **seo-sitemap** - XML sitemap analysis and generation
9. **seo-geo** - AI Overviews, GEO, and entity grounding
10. **seo-agentic** - Agent readiness (Lighthouse Agentic Browsing, WebMCP, discovery)
11. **seo-plan** - Strategic SEO planning by industry
12. **seo-programmatic** - Programmatic SEO at scale
13. **seo-competitor-pages** - Competitor comparison pages
14. **seo-hreflang** - International SEO and hreflang validation
15. **seo-local** - Local SEO (GBP, NAP, citations, reviews)
16. **seo-maps** - Maps intelligence (geo-grid, GBP, competitors)
17. **seo-google** - Google SEO APIs (GSC, PSI, CrUX, GA4, reports)
18. **seo-backlinks** - Backlink profile analysis
19. **seo-cluster** - Keyword opportunities, PAA, gaps, and semantic clustering
20. **seo-sxo** - Search Experience Optimization
21. **seo-drift** - SEO drift monitoring
22. **seo-ecommerce** - E-commerce SEO
23. **seo-flow** - FLOW framework integration
24. **seo-dataforseo** - Live SERP and keyword data via DataForSEO MCP (extension mirror)
25. **seo-image-gen** - AI image generation for SEO assets (extension mirror)
26. **seo-bing** - Bing Webmaster Tools and IndexNow (extension mirror)
27. **seo-shopify** - Shopify Crawler Access signed crawl (extension mirror)
28. **seo-posthog** - PostHog analytics via MCP (extension mirror)

### Optional Extensions

The following ship in `extensions/` rather than `skills/` and require a separate
installer to activate (see each extension's `install.sh`/`install.ps1`):

All optional extensions are reachable through `/seo` subcommands once
installed: firecrawl, dataforseo, and image-gen, plus `/seo ahrefs`,
`/seo bing`, `/seo matomo`, `/seo posthog`, `/seo profound`, `/seo seranking`,
`/seo shopify`, and `/seo unlighthouse`. Each installs as its own sub-skill,
so the model also auto-routes to their descriptions without the `/seo` prefix.
The seo-dataforseo, seo-image-gen, seo-bing, seo-shopify and seo-posthog skills
already ship in `skills/` as mirrors; their installers only add what the skill
needs (an MCP server, API keys, or a `.shopify-env` template).

- **seo-firecrawl** -- Full-site crawling and site mapping via Firecrawl MCP. Install
  via `extensions/firecrawl/install.sh` (Unix) or `extensions/firecrawl/install.ps1`
  (Windows). Once installed, invoke via `/seo firecrawl <command>`.
- **seo-matomo** -- Self-hosted or Matomo Cloud Reporting API as a GA4
  alternative or complement. Install via
  `extensions/matomo/install.sh` (Unix) or `extensions/matomo/install.ps1`
  (Windows). Once installed, invoke via `/seo matomo <command>` or rely
  on the audit orchestrator to spawn the seo-matomo agent automatically
  when credentials are present.
