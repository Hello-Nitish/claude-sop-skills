---
name: seo-ecommerce
description: >
  Analyze ecommerce SEO across product pages, product schema, Shopping
  visibility, marketplace signals, and keyword gaps. Use only for stores,
  catalogs, or product listings.
user-invocable: true
argument-hint: "<url or keyword>"
license: MIT
compatibility: "Enhanced with DataForSEO Merchant API (optional)"
metadata:
  author: AgriciDaniel
  original_author: "Matej Marjanovic (Pro Hub Challenge)"
  version: "2.7.1"
  category: seo
---

# E-commerce SEO Analysis

Comprehensive product page optimization, marketplace intelligence, and
competitive pricing analysis. Works standalone (on-page + schema) and with
DataForSEO Merchant API for live Google Shopping and Amazon data.

## Commands

| Command | Purpose | DataForSEO? |
|---------|---------|-------------|
| `/seo ecommerce <url>` | Full e-commerce SEO analysis of a product page or store | Optional |
| `/seo ecommerce products <keyword>` | Google Shopping competitive analysis | Required |
| `/seo ecommerce gaps <domain>` | Keyword gap: organic vs Shopping visibility | Required |
| `/seo ecommerce schema <url>` | Product schema validation and enhancement | No |

---

## Output Template

```
## E-commerce SEO Report: [URL or Keyword]

### Overall Score: XX/100

### Product Page SEO
- Schema Completeness: XX/100
- Title & Meta: XX/100
- Image Optimization: XX/100
- Content Quality: XX/100
- Internal Linking: XX/100

### Marketplace Intelligence (if DataForSEO available)
- Google Shopping Listings: N products found
- Price Range: $XX - $XX (median: $XX)
- Top Seller: [name] (XX% market share)
- Amazon Comparison: [available/not checked]

### Top Recommendations
1. [Critical] ...
2. [High] ...
3. [Medium] ...

Generate a PDF report? Use `/seo google report`
```

## Map (load only what the task needs)

| Section | File | ~tokens |
|---|---|---|
| 1. Product Page Analysis (No DataForSEO Needed) | [references/02-1-product-page-analysis-no-dataf.md](references/02-1-product-page-analysis-no-dataf.md) | 604 |
| 2. Google Shopping Intelligence (DataForSEO Merchant API) | [references/03-2-google-shopping-intelligence-d.md](references/03-2-google-shopping-intelligence-d.md) | 418 |
| 3. Amazon Marketplace (DataForSEO) | [references/04-3-amazon-marketplace-dataforseo.md](references/04-3-amazon-marketplace-dataforseo.md) | 218 |
| 4. Marketplace Keyword Gaps | [references/05-4-marketplace-keyword-gaps.md](references/05-4-marketplace-keyword-gaps.md) | 361 |
| 5. Product Schema Enhancement | [references/06-5-product-schema-enhancement.md](references/06-5-product-schema-enhancement.md) | 691 |
| Cross-Skill Integration | [references/07-cross-skill-integration.md](references/07-cross-skill-integration.md) | 274 |
| UCP: Universal Commerce Protocol (live) | [references/08-ucp-universal-commerce-protocol.md](references/08-ucp-universal-commerce-protocol.md) | 508 |
| Error Handling | [references/09-error-handling.md](references/09-error-handling.md) | 209 |
| Security | [references/11-security.md](references/11-security.md) | 201 |
