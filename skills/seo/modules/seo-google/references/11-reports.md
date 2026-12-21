## Reports

After any analysis command, offer to generate a PDF, Interactive HTML Workbench, or XLSX report.

### `/seo google report <type>`

Generate an enterprise A4 PDF, Interactive HTML Workbench, or multi-sheet XLSX workbook with charts, embedded screenshots, and validated audit data.

**Script:** `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run google_report.py --type <type> --data <json> --domain <domain> --format <pdf|html|xlsx|both|all>`

| Type | Input | Output |
|------|-------|--------|
| `cwv-audit` | PSI + CrUX + CrUX History data | Core Web Vitals audit with gauges, timelines, distributions |
| `gsc-performance` | GSC query data | Search Console report with query tables, quick wins |
| `indexation` | Batch inspection data | Indexation status with coverage donut chart |
| `full` | Full audit envelope (`audit-data.json`) with or without Google API data | Comprehensive SEO report (A4 PDF, Interactive HTML Workbench via `--format html`, full-audit multi-sheet XLSX via `--format xlsx`, embedded desktop/mobile ATF screenshots, and 2x2 Effort-vs-Impact SVG quadrant) |

**Format & Branding Notes:**
- `--format html` builds the self-contained Interactive HTML Workbench (one-click Copy buttons for Fix Kit snippets, severity filters, and interactive checklist tracking).
- `--format xlsx` exports a multi-sheet full-audit workbook (scores, findings, keywords, PAA, competitors, content gaps, action plan, and Google API tabs when present).
- **Non-Google full-audit branding:** `--type full` works without Google API credentials; the Google API badge ("Powered by Google APIs") renders only when Google API sections are actually present in the input JSON.
- **Optional white-label flags:** Pass `--prepared-by "<Agency Name>"` (default `"Claude SEO"`), `--client-name "<Client Name>"`, and `--accent-color "#RRGGBB"` (hex validated; default `#1e3a5f`) to customize the executive cover, footer, and brand accent color.
- **Validation gate:** Full-audit runs automatically invoke `validate_audit_data.py` to check score math, strict null precision on unmeasured keyword fields, and fix-kit placeholders.

**Workflow:**
1. Run data collection commands (`pagespeed`, `gsc`, `inspect-batch`, or `/seo audit`)
2. Save JSON output to file: `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run pagespeed_check.py <url> --json > data.json`
3. Generate report: `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run google_report.py --type full --data data.json --domain <domain> --format all`

**Convention:** After completing analysis, suggest: "Generate a PDF or Interactive HTML report? Use `/seo google report <type>`"

---
