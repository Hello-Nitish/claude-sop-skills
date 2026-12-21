## Error Handling

| Error | Cause | Resolution |
|-------|-------|-----------|
| No sources configured | No API keys, no DataForSEO | Run `/seo backlinks setup` |
| Moz rate limit | Free tier: 1 req/10s | Wait 10 seconds, retry. Built into script. |
| Bing site not verified | Site not verified in Bing | Verify at https://www.bing.com/webmasters |
| CC download timeout | Large graph file, slow connection | Use `--timeout 180` flag |
| DataForSEO unavailable | Extension not installed | Run `./extensions/dataforseo/install.sh` |
| No backlink data returned | Domain too new or very small | Note: small sites may have <10 backlinks |

**Fallback cascade:**
1. DataForSEO available? → Use as primary (confidence: 1.0)
2. Moz configured? → Use for DA/PA/spam/anchors (confidence: 0.85)
3. Bing configured? → Use for registered-property links and comparison only
   when both properties are accessible (confidence: 0.70)
4. Moz not configured but Keywords Everywhere is? → Use for a Profile Overview
   rank-only fallback (confidence: 0.60; single metric, no link counts/anchors)
5. Always: Common Crawl for domain-level metrics (confidence: 0.50)
6. Always: Verification crawler for known link checks (confidence: 0.95)
7. Nothing works? → "Run `/seo backlinks setup` to configure free APIs"
