## Phase 4: Generate the HTML Dashboard

Build a single, self-contained HTML file as the final deliverable. Save it to
`<data-dir>/plans/` (the folder from Source Selection) with a versioned filename:

- First ever report: `compound-planning-report.html`
- Second report: `compound-planning-report-v2.html`
- Third report: `compound-planning-report-v3.html`
- And so on.

The version number was determined in Phase 0 based on existing reports found.

**If this is an incremental report**, the header should indicate the analysis
period (e.g., "March 15 – March 31, 2026") and include a subtitle noting
"Incremental analysis — see v{N-1} for earlier findings." The narrative in
section 1 should frame findings as what's new or changed since the last report,
not as a complete picture. Overall stats in the header (file counts, revision
rate) should still reflect the full archive for context.

Read the template at `assets/report-template.html` for the **design language
only**. The template contains example data from a previous analysis — ignore all
data values, quotes, and percentages in the template. Use only its visual design:
colors, typography, spacing, component styles, and layout patterns.

### Design Language (from template)

- **Palette:** Light mode, warm off-white (#FDFCFB), text in slate scale, amber
  for highlights/accents, emerald for positive, rose for negative, indigo for
  action elements
- **Typography:** Playfair Display (serif, for narrative headings), Inter (sans,
  for body/data), JetBrains Mono (mono, for code/phrases) — Google Fonts CDN
- **Layout:** Single-column, max-width 1024px, generous vertical whitespace (128px
  between major sections), editorial/narrative-first aesthetic
- **Tone:** Calm, reflective, authoritative. Like a personal retrospective journal,
  not a monitoring dashboard.

### Page Frame (header + footer)

Before the 7 sections, the page has:

- **Header:** Report title on the left (Playfair Display, ~36px), project name +
  date range below it in light meta text. On the right: file counts in mono
  (e.g., "223 denials · 71 days"). Separated from content by
  a bottom border. Generous bottom padding before section 1.

- **Footer:** After section 7. Top border, centered italic Playfair Display tagline
  summarizing the corpus (e.g., "Analysis of X denied plans from the Plannotator
  archive.").
