---
name: slidev
description: >-
  Developer-friendly interactive presentations using Markdown and Vue.js (Slidev).
  Supports live code syntax highlighting (Shiki), interactive Vue components, Mermaid architecture diagrams,
  LaTeX math, speaker notes, presenter mode, and PDF/SPA export.
---

# 💻 Slidev — Developer-First Interactive Slide Decks

**Slidev** (`sli.dev`) enables developers to author rich, interactive technical presentations in pure Markdown (`slides.md`) with Vue.js components, live code blocks, and diagramming.

## When to Use Slidev (`/ppt slidev`)
- Technical architecture walkthroughs, engineering reviews, and conference tech talks.
- Presentations requiring live syntax-highlighted code snippets, step-by-step code diffs (`{1|2-4|all}`), or Mermaid flowcharts.
- Interactive web-based decks exported as Single-Page Applications (SPAs) or clean PDFs.

## Quick Scaffold & Build Commands
```bash
# 1. Create or run a Slidev presentation
npx slidev slides.md

# 2. Export to PDF or static SPA
npx slidev export slides.md --output deck.pdf
npx slidev build slides.md --out dist/
```

## Slidev Authoring Standards (`slides.md`)
1. **Frontmatter Configuration**:
   ```yaml
   ---
   theme: seriph # or default, apple-basic, bricks
   highlighter: shiki
   lineNumbers: true
   drawings:
     persist: false
   transition: slide-left
   title: Presentation Title
   ---
   ```
2. **Slide Separators**: Separate slides using `---` on its own line.
3. **Two-Column Layouts & Callouts**:
   ```markdown
   ---
   layout: two-cols
   ---

   # Left Column
   - Key architecture insight

   ::right::

   ```ts {1-3|5-7}
   // Highlighted code step-by-step
   ```
   ```
4. **Native Diagrams & Math**:
   - Embed `mermaid` blocks directly for flowcharts and sequence diagrams.
   - Embed KaTeX math using `$ ... $` and `$$ ... $$`.
5. **Speaker Notes**: Add presenter notes at the bottom of any slide inside HTML comments `<!-- Speaker note here -->`.
