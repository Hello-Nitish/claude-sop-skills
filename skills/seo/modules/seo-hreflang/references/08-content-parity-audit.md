## Content Parity Audit

**Command:** `/seo hreflang audit <directory-or-url>`

Audit content parity across all language versions of a site or local content directory.

Load `references/content-parity.md` for the full parity matrix and scoring methodology.

**What it checks:**
- Page existence across all declared languages
- Section structure equivalence (H2/H3 count)
- SEO element parity (title, meta, schema localization)
- Word count ratio validation (DE should be 25-35% longer than EN, JA 10-25% shorter)
- Freshness tracking (stale translations detected via timestamps)
- Cultural marker scanning (foreign brands, wrong legal references, untranslated elements)

**Output:** Parity matrix table with per-page scores and prioritized action items.
