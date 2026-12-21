## Image Generation Prompt Template

This is the complete prompt to fill in and send to the generate-diagram script. Replace every `[placeholder]` with real content for the user's topic.

Always prepend this line at the top of the prompt:
```
These three reference images show the exact visual style I want you to replicate. Match the hand-drawn marker style, layout structure, Amigoscode purple (#7F56D9) accent colour, numbered circles, section headings with underlines, and illustration quality exactly.
```

Then the main template:

```
Create a hand-drawn educational diagram on a clean digital canvas —
like detailed notes a senior dev wrote by hand but scanned perfectly flat.

**Dimensions:** 1000px wide by 1300px tall. Exactly 1000x1300.
Portrait orientation. All content must fit within this canvas
without cropping or overflow.

**Critical style rules:**
- PURE WHITE background — hex #FFFFFF, RGB(255,255,255).
  Do NOT add any paper texture, grain, noise, shadow, or vignette.
  Do NOT make it look like paper or a physical surface.
  Do NOT add warmth, coolness, or any tint whatsoever.
  The background must be completely flat, clean, digital white —
  the same as a blank PNG canvas exported from Photoshop.
  Treat the background as a digital document, not a physical material.
- IMPORTANT: NO title text anywhere on the diagram. Start directly
  with the two intro blurbs. No heading, no banner, no label,
  no box with the topic name. If you are about to draw a title — STOP.
- NO whiteboard frame, NO sticky notes, NO coloured boxes, NO banner headers
- Everything hand-drawn like someone sketched it with markers
- Feels like clean, detailed how-to notes — easy to scan, not cluttered
- Bold ALL CAPS marker-style font for section headings only
- Remaining text in casual handwritten marker style — slightly imperfect
- Hand-drawn numbered circles for each step — outline style only

**Theme colour rules (auto-detected from icon):**

The primary accent colour should match the technology's official brand.
Look up the icon you chose for Step 4 and use that technology's brand colour.

Common mappings (use these, or look up the correct hex for any technology):
- kubernetes → #326CE5 (blue)
- docker → #2496ED (blue)
- git → #F05032 (orange-red)
- java → #E76F00 (orange)
- spring → #6DB33F (green)
- github/githubactions → #181717 (black)
- kafka → #231F20 (dark)
- intellij → #FE315D (pink)
- claude/claudecode → #D97757 (coral)
- postgresql → #4169E1 (blue)
- redis → #DC382D (red)
- mongodb → #47A248 (green)
- react → #61DAFB (cyan)
- python → #3776AB (blue)
- rust → #DEA584 (copper)
- go → #00ADD8 (cyan)
- typescript → #3178C6 (blue)
- No icon / generic → #7F56D9 (Amigoscode purple)

If the user says "use amigoscode theme" or "use purple", override
with #7F56D9 (Amigoscode purple) instead.

Apply the chosen primary colour to: section headings, underlines,
numbered circles, arrows, and coloured segments beneath intro blurbs.

- Dark: #181D2F (Amigoscode dark navy) — always used for body text and outlines
- Background: #FFFFFF (white) — canvas only
- Icons and illustrations use full original brand colours

**Icon rules:**
- All icons rendered in flat bold colour — not outline, not gradient,
  not faded. Solid filled colour like a sticker or flat illustration.

**Illustration rules:**
- Each step must have a small hand-drawn illustrative sketch, not just
  a symbol. Draw a small scene that visually explains the concept.
- All sketches hand-drawn, rough, energetic — not clipart, not flat icons

**Arrow rules:**
- Arrows connect steps WITHIN each section only (1→2→3→4 and 5→6→7→8).
- Do NOT draw any arrow between Section 1 and Section 2.
  Step 4 does NOT connect to Step 5. There is a clear visual break
  between the two sections — the section heading acts as the separator.
- No step should have two outgoing arrows.
- All arrows use the chosen theme colour.

**Tone:** Clean, simple, senior dev hand-drawn notes. Rich coloured
illustrations per concept. Amigoscode brand colours throughout.
Not childish, not cluttered.

**Top blurbs:**
- Left: What [TOPIC] is — [one punchy line, max 20 words]
- Right: Why it matters — [one punchy line, max 20 words]

**Spacing rule:** Leave a LARGE visible gap (about 80-100px of white space)
between the top blurbs and the first section heading below them.
This is important — the intro blurbs and the section content must feel
like two clearly separate zones. Do not let them run together.
Think of it as a paragraph break, not a line break.

**Section 1: [SECTION NAME — 3 words max, ALL CAPS]**
(#7F56D9 underline)
Subtext: [One line explaining what this section covers]
  1. [Concept name] — [one line explanation, max 20 words]
     | Draw: [specific hand-drawn scene — boxes, arrows, labels]
  2. [Concept name] — [one line explanation, max 20 words]
     | Draw: [specific hand-drawn scene]
  3. [Concept name] — [one line explanation, max 20 words]
     | Draw: [specific hand-drawn scene]
  4. [Concept name] — [one line explanation, max 20 words]
     | Draw: [specific hand-drawn scene]

**Section 2: [SECTION NAME — 3 words max, ALL CAPS]**
(#7F56D9 underline)
Subtext: [One line explaining what this section covers]
  1. [Concept name] — [one line explanation, max 20 words]
     | Draw: [specific hand-drawn scene]
  2. [Concept name] — [one line explanation, max 20 words]
     | Draw: [specific hand-drawn scene]
  3. [Concept name] — [one line explanation, max 20 words]
     | Draw: [specific hand-drawn scene]
  4. [Concept name] — [one line explanation, max 20 words]
     | Draw: [specific hand-drawn scene]

**Arrow flow (within sections only — NO arrow between sections):**
Section 1: [Step 1] → [Step 2] → [Step 3] → [Step 4]
Section 2: [Step 5] → [Step 6] → [Step 7] → [Step 8]
(Do NOT connect Step 4 to Step 5 — the section heading is the separator.)
```
