---
name: ppt
description: 'Presentation and slide-deck suite: research-first narrative, native editable PowerPoint with render-lint-fix QA, animated HTML decks, Bento dashboards, Slidev decks, NanoBanana visual reels, SVG/HTML infographics. Sub-commands: pptx, web, deck, slidev, nano-ppt, infographic, theme.'
argument-hint: "[pptx|web|deck|slidev|nano-ppt|infographic|theme] [topic/data]"
tags: [ppt, powerpoint, pptx, slides, frontend-slides, presentation, slidev, nanobanana, bento, infographics, themes]
---

# 📊 PPT — Master Presentation & Visual Storytelling Suite

The **PPT** suite is a fast-routed presentation orchestrator. **Read only the single module matching the user's target format** — do not load all submodules into context.

---

## 🛡️ Step 3: Render-Lint-Fix Quality Gate (Mandatory Before Delivery)

*(Absorbed from Peter Kalmstrom's `building-powerpoint-decks` defect standard)*

### For Native PowerPoint (`/ppt pptx`) — [`QA_LINT_CHECKLIST.md`](modules/pptx/QA_LINT_CHECKLIST.md)
1. **Geometry & Overflow**: Verify 16:9 dimensions (`13.333 × 7.5 in`), zero `offslide_shape` (> 2 pt), zero `shape_overlap`, zero `text_overflow`, and delete any `unused_placeholder`.
2. **Typography & Contrast**: Enforce body text floor (`≥ 12 pt` on 960pt / `≥ 18 pt` on Full HD), headline `≤ 55 chars` / `≤ 2 lines`, and WCAG contrast (`≥ 4.5:1` normal, `≥ 3:1` large).
3. **Media & Charts**: Zero `picture_stretched` (> 3%), descriptive `alt_text` on all images/charts, custom theme palette on charts (no Office defaults), and legend placed cleanly on the right.
4. **Numerical Fidelity**: Cross-check that slide text sums/percentages match chart series and tables (`figure_mismatch`), and cite material sources in speaker notes (`Sources: ...`).
5. **Visual Render Check**: Generate slide thumbnails (`scripts/thumbnail.py`) and inspect rendered pages for clipping or alignment defects before finalizing.

### For HTML / Web Slides (`/ppt web`, `/ppt deck`)
1. **Fixed 16:9 Stage**: Verify `1920×1080` uniform viewport scaling with zero horizontal/vertical overflow and no content reflow breaking slide composition.
2. **Viewport Verification**: Inspect rendered HTML slides across desktop (`1280×720`) and mobile viewports to confirm zero clipped cards or overlapping text.

## Map

| Section | Load |
|---|---|
| ⚡ Step 1: Fast-Path Format Router (Pick One First) | [references/01-step-1-fast-path-format-router-pick-one.md](references/01-step-1-fast-path-format-router-pick-one.md) |
| 🧠 Step 2: Research-First Narrative Engine (Mandatory Before Writing Slides) | [references/02-step-2-research-first-narrative-engine-m.md](references/02-step-2-research-first-narrative-engine-m.md) |

Module index (name, use, size): [modules/INDEX.md](modules/INDEX.md)

Editable deck in the native DeckCraft app instead: [`/art_connect`](../art_connect/SKILL.md).
