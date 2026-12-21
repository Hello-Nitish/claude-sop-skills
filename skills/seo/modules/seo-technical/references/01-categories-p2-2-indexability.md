_Part 2 of section: Categories_

### 2. Indexability
- Canonical tags: self-referencing, no conflicts with noindex
- Duplicate content: near-duplicates, parameter URLs, www vs non-www
- Canonicalization fixes can take time: Google may retain corrected pages in a
  duplicate cluster for **up to two weeks** while re-evaluating them. Do not
  interpret an unchanged canonical immediately after a fix as proof that the
  fix failed.
- Thin content: pages below minimum word counts per type
- Pagination: crawlable `<a href>` links to each page (Google no longer uses rel=next/prev; it announced this in 2019); give each page a self-referencing canonical; load-more and infinite scroll need paginated URLs behind them
- Hreflang: correct for multi-language/multi-region sites
- Index bloat: unnecessary pages consuming crawl budget

### 3. Security
- Run `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run transport_check.py <url>` and report its `findings` with their severities. It reads the TLS certificate (validity, days to expiry, host and www coverage, trust), grades the security headers below plus Permissions-Policy and cookie flags, and checks the http to https and www redirects.
- HTTPS: enforced, valid certificate. Mixed content is not covered by the script; `page_checks.py` reports it as `mixed-content`.
- Security headers:
  - Content-Security-Policy (CSP)
  - Strict-Transport-Security (HSTS)
  - X-Frame-Options
  - X-Content-Type-Options
  - Referrer-Policy
- HSTS preload: `headers.hsts.meets_preload_requirements` covers the header, certificate and redirect rules only, not inclusion in the preload list.
- Security headers are a security and trust matter, not a confirmed ranking signal; HTTPS itself is a lightweight one.
- **Back-button hijacking** (spam-policy violation, malicious practices): flag pages that defeat the Back button via `history.pushState`/`replaceState` (including scripts injected by third-party ad/library platforms). Added to Google's spam policies 2026-04-13; **enforcement live since 2026-06-15** (manual actions + automated demotions): treat as Critical.
- **Server stack CVE exposure** (read-only): detect when the site runs a
  server-side stack carrying a known critical CVE, so the owner can patch or
  take it offline. Read the stack from the normal response for the audited URL
  (`X-Powered-By`, `Set-Cookie: PHPSESSID`, WordPress `wp-json`/`generator`
  signals, static/Node markers like `_next/static`); never fuzz or send
  exploit payloads. Ask whether the user owns the site before requesting any
  other path. The current PHP critical-RCE advisory (CVE-2026-109618 /
  CVE-2026-109619, CVSS v4.0 9.2, fixed in PHP 8.5.12 / 8.4.27 / 8.3.36 /
  8.2.35), detection signals, and reporting bands are in
  `references/stack-cve-exposure.md`. A version string below the fixed list is
  High (likely exposed, confirm with the host), because distributions backport
  fixes without changing it; it is Critical only when the owner confirms an
  unpatched build. A managed or static host with no PHP signal is not exposed by
  this advisory.
