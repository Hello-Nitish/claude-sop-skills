## PostHog Integration (Optional)

If PostHog MCP tools (`mcp__posthog__exec` or `mcp__PostHog__exec`) are available, spawn the `seo-posthog` agent to enrich the audit with read-only HogQL analytics: organic sessions, top landing pages, conversion trends, and Core Web Vitals telemetry. Works alongside `seo-google` or as a GA4 alternative, and is constrained to read-only queries by `hooks/pretool-guard.py` on plugin installs.
