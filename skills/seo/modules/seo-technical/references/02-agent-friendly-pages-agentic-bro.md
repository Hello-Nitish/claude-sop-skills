## Agent-Friendly Pages & Agentic Browsing

Agent readiness has its own sub-skill: `/seo agentic <url>` (`seo-agentic`).
It owns the Lighthouse **Agentic Browsing** category (a fraction, X of N, not
a 0-100 score), the accessibility tree for agents, AI agent access policy,
llms.txt, Markdown delivery, ai-catalog.json, `/.well-known` discovery files,
and WebMCP. During a technical audit, record only these two signals and point
to `seo-agentic` for the rest:

- JS rendering: primary content missing from the raw HTML also hides it from
  agents that do not run JavaScript.
- A 5xx robots.txt, which compliant crawlers read as "disallow everything".

```bash
"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run agent_ux_check.py https://example.com --json
```

The Agent-UX 0-100 score above is a local heuristic. Keep it distinct from the
Lighthouse fraction, and surface its findings as opportunities, not failures.
A failing Lighthouse `agent-accessibility-tree` audit is different: `seo-agentic`
rates it P0, because it is Google's own measured check.
