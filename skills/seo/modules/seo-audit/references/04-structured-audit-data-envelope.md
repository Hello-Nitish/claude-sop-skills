## Structured Audit Data Envelope

Write `{domain}-audit/audit-data.json` following `references/audit-deliverables.md` so `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run google_report.py --type full --data {domain}-audit/audit-data.json --domain <domain> --output-dir {domain}-audit/ --format all` renders full reports even when Google API data is unavailable:

```json
{
  "meta": {
    "domain": "example.com",
    "url": "https://example.com/",
    "audit_date": "2026-05-01",
    "pages_crawled": 0,
    "html_pages": 0,
    "sitemap_urls": 0,
    "data_sources": [],
    "unavailable": []
  },
  "summary": {
    "health_score": 0,
    "business_type": "detected type",
    "top_findings": [],
    "quick_wins": []
  },
  "categories": [
    {
      "name": "Technical SEO",
      "score": 0,
      "weight": 22,
      "what_works": [],
      "findings": [
        {
          "title": "Finding title",
          "severity": "Critical|High|Medium|Low|Info",
          "description": "Evidence-backed detail",
          "recommendation": "Specific fix",
          "effort": "Low|Medium|High",
          "surface": "Codebase/CMS|Off-Site Accounts|Hosting/DNS",
          "verify_check": "Verification or falsification check"
        }
      ]
    }
  ],
  "keyword_opportunities": {"data_source": "WebSearch", "note": "", "items": []},
  "paa_and_questions": {"data_source": "SERP PAA | Question-mining fallback", "items": []},
  "competitor_comparison": {"selection_method": "", "competitors": [], "dimensions": []},
  "content_gaps": [],
  "ai_readiness": {"summary": "", "score": 0, "citability_score": 0, "agentic_fraction": "", "llms_txt": "", "crawlers": {}},
  "assistant_visibility": {"tested_date": "", "recheck_date": "", "method": "Search & Entity Grounding Check (WebSearch Proxy) | Live Assistant Visibility Snapshot", "disclaimer": "", "queries": []},
  "offsite_entity": {"canonical_name": "", "alternate_names": [], "profiles": [], "fact_contradictions": []},
  "fix_kit": {"fixes_dir": "fixes/", "unconfirmed_facts": [], "files": []},
  "supplementary": {"backlinks": {}, "sxo": {}, "visual_mobile": {}},
  "limitations": [],
  "recheck": {"target_date": "", "checks": []},
  "action_plan": {
    "phases": [
      {"name": "Phase 1: Critical Fixes", "timeframe": "Week 1", "items": []},
      {"name": "Phase 2: High-Impact Improvements", "timeframe": "Weeks 2-3", "items": []},
      {"name": "Phase 3: Content & Authority", "timeframe": "Month 2", "items": []},
      {"name": "Phase 4: Monitoring & Iteration", "timeframe": "Ongoing", "items": []}
    ]
  },
  "artifacts": {
    "findings_dir": "findings/",
    "screenshots_dir": "screenshots/",
    "fixes_dir": "fixes/"
  },
  "psi": {},
  "crux": {},
  "crux_history": {},
  "gsc": {},
  "inspection": {}
}
```

Omit empty optional Google API blocks (`psi`, `crux`, `crux_history`, `gsc`, `inspection`) when not collected, and never invent unmeasured metrics.
