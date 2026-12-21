---
name: ppt-builder
description: >-
  Presentation and slide builder: enforces 16:9 full HD layout, Bento style, IIM Ahmedabad executive-level quality, blur effects, technical infographics, and punchy headline takeaways.
---

# Presentation & Slide Builder (Executive Bento Edition)

Build executive-grade presentation decks (.pptx / slides) following premier business-school caliber standards (IIM Ahmedabad level) and modern Bento-style modular layouts.

## Core Slide Rules & Standards

### 1. Canvas & Dimensions
- Maintain strict **16:9 aspect ratio** formatted for Full HD landscape display (1920×1080 reference resolution).
- Scale typography and element margins proportionally.

### 2. Visual Effects & Bento Architecture
- **Bento Tile Layout**: Group content into modular tiles with consistent gutters (24-32px), rounded corners (12-16px), and disciplined visual weight.
- **Background & Depth**: Incorporate subtle background blur / glassmorphism card effects with high contrast between text and background.
- **Content Alignment**: Dynamically scale font sizes and padding so each tile fits neatly without overflow or awkward empty space.

### 3. IIM Ahmedabad Quality Standards
- **Takeaway Headlines**: The headline is the conclusion, not the topic (e.g., *"Operating margins expanded 420 bps from supply chain optimization"*, never *"Financial Overview"*).
- **Executive Rigor**: Every claim must be backed by quantifiable metrics, structured frameworks, or clear rationale.
- **Zero Fluff**: Aggressively cut filler words and throat-clearing sentences. Preserve only high-signal insights.
- **Accent Highlighting**: Emphasize exactly one critical keyword or number per headline with an accent color or pill badge.

### 4. Technical Infographics & Data Visuals
- Infographics must be detailed, technically precise, and visually compelling.
- Convert raw bulleted lists into visual architecture diagrams, process flows, metric comparison cards, or structured matrix grids.
- Data charts must highlight the single insight the chart proves, not just label the axes.

---

## Commands & Workflows

| Command | Action |
| :--- | :--- |
| `/ppt-builder create <topic/notes>` | Build a full slide deck outline and slide-by-slide copy from raw notes |
| `/ppt-builder slide <topic>` | Draft a single high-impact Bento-style executive slide |
| `/ppt-builder polish` | Audit and upgrade existing slide copy against the IIM executive standard |

---

## Detailed References

For full Bento grid specifications, color palettes, slide deck rhythm, and code-generation templates, see:
- [Presentation Builder System Prompt](references/presentation-prompt.md)
