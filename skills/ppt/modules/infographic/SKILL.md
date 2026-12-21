---
name: infographic
description: "Generate 'HOW X WORKS' educational infographic diagrams for Amigoscode — hand-drawn style diagrams about backend/Java topics, composited onto a branded HTML template and screenshotted into a final PNG. Use this skill whenever the user wants to create an infographic, a 'how X works' diagram, an educational diagram, a tech explainer image, or mentions 'infographic', 'how does X work diagram', 'create a diagram about', 'explain X visually', or any request to produce a branded Amigoscode educational visual. Even if the user just names a topic like 'Docker', 'Kafka', 'Kubernetes', 'Spring Boot', etc. and wants a visual explanation — this skill applies. Triggers on: 'infographic', 'how X works', 'diagram about', 'explain visually', 'educational poster', 'Amigoscode diagram'."
---

# Infographic — "HOW X WORKS" Diagram Generator

Generate branded educational infographic diagrams. The user provides a topic, you generate everything and deliver a final PNG plus caption.

**Two required deliverables for every run:**
1. The final branded PNG (Steps 1 to 5)
2. `caption.txt` (Step 6)

You are NOT done until BOTH exist in the output folder. Create a todo per step so the caption is not skipped. The image alone is an incomplete result.

Branding (logo, footer text) is configurable. See **Step 0**. The first time the skill runs it asks for these and saves them to `config.json`.

## Prerequisites

- A `GEMINI_API_KEY` (from https://aistudio.google.com/apikey). Export it in your shell, or copy `.env.example` to `.env` and add it there.
- Node.js with `npx` available. The generator runs via `tsx` and the screenshot step uses Playwright.
- Run `npm install` once in the repo root to install dependencies.

Paths below are written relative to the skill's own directory (the folder containing this `SKILL.md`), referred to as `SKILL_DIR`. Run commands from there, or substitute the absolute install path.

## Output Structure

All output goes into a **capitalized folder with spaces** under the configured output directory (`config.json` field `outputDir`, default `~/infographics`):

```
<outputDir>/How [Topic] Works/
├── How [Topic] Works Raw.jpg    ← the raw hand-drawn diagram from Gemini
├── How [Topic] Works.html       ← intermediate HTML (template + diagram)
├── How [Topic] Works.png        ← FINAL branded image (Playwright screenshot)
└── caption.txt                  ← dev-friendly explanation, no hashtags
```

Examples (with the default `outputDir`):
- `~/infographics/How Docker Works/`
- `~/infographics/How Kafka Works/`
- `~/infographics/How API Gateway Works/`

## Rules for filling in the template

- Target audience: mid to senior Java and backend developers
- Concepts must be technically accurate and interview-relevant
- Each "Draw" description must be a specific visual scene — describe boxes, arrows, labels, flow — not just an icon name
- Section names must be short, punchy, ALL CAPS, max 3 words
- Arrow flow must be exactly 8 steps — 4 from Section 1 then 4 from Section 2, no branching, one direction only
- Use the auto-detected theme colour from the icon (or #7F56D9 Amigoscode purple for generic topics)
- Never add extra sections, commentary, or text outside the template
- Replace every [placeholder] with real content for the topic

## Reference Images

The `assets/` directory contains reference images that show the exact visual style to match:

- `assets/reference-rate-limiting.jpeg` — "How Rate Limiting Works" diagram
- `assets/reference-linux-processes.jpeg` — "How Linux Processes Work" diagram
- `assets/reference-kafka.jpeg` — "How Kafka Works" diagram

Always pass **all three** reference images via `--ref` flags to `generate-diagram.ts` so Gemini gets maximum visual context for style-matching.

## Map (load only what the task needs)

| Section | File | ~tokens |
|---|---|---|
| Step-by-Step Workflow (part 1: Step 0: Load configuration (first-run onboarding)) | [references/03-step-by-step-workflow-p1-step-0-load-configuration-first.md](references/03-step-by-step-workflow-p1-step-0-load-configuration-first.md) | 676 |
| Step-by-Step Workflow (part 2: Step 4: Create the branded HTML) | [references/03-step-by-step-workflow-p2-step-4-create-the-branded-html.md](references/03-step-by-step-workflow-p2-step-4-create-the-branded-html.md) | 863 |
| Step-by-Step Workflow (part 3: Step 5: Screenshot with Playwright (headless)) | [references/03-step-by-step-workflow-p3-step-5-screenshot-with-playwrigh.md](references/03-step-by-step-workflow-p3-step-5-screenshot-with-playwrigh.md) | 1154 |
| Step-by-Step Workflow (part 4: Step 7: Update the CSV tracker (OPTIONAL)) | [references/03-step-by-step-workflow-p4-step-7-update-the-csv-tracker-op.md](references/03-step-by-step-workflow-p4-step-7-update-the-csv-tracker-op.md) | 385 |
| Image Generation Prompt Template | [references/04-image-generation-prompt-template.md](references/04-image-generation-prompt-template.md) | 1496 |
| HTML Template | [references/07-html-template.md](references/07-html-template.md) | 320 |
