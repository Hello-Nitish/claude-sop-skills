---
name: design-craft
description: "Raise the visual quality of any design output (web pages, UI, slides, video frames, documents) with a brief, reference, draft, critique, fix and verify loop. Use for landing pages, layouts, backgrounds, footers, navbars, call-to-action blocks, font pairings, or when a design feels generic. NOT for code logic or research."
---

# Design Craft

A loop for any visual task. It does not replace `/designer` (UI build), `/ppt` (decks) or `/ai-video-editor` (video). It adds references and a critique pass to them.

## The loop

1. **Brief**: write down the audience, the one job of the page or frame, and the feeling in three words.
2. **Reference**: open one or two free examples for the part you need (see [references/sources.md](references/sources.md)). Note what they do; never copy their assets.
3. **Draft**: build the first version with the rules in [references/rules.md](references/rules.md).
4. **Critique**: run the checklist for the output type in [references/checklists.md](references/checklists.md). Name the three weakest points.
5. **Fix**: change only those three. Re-check.
6. **Verify**: contrast, focus, mobile width and console checks in the target (browser, slide render, or video frame). State what you measured.

Stop when the checklist passes. Do not add scope.

## Load on demand

| Need | Load |
|---|---|
| Navbar, footer, call-to-action, font pairing examples | [references/sources.md](references/sources.md) |
| Layout, type, colour and spacing rules | [references/rules.md](references/rules.md) |
| Background and texture effects | [references/effects.md](references/effects.md) |
| Pass/fail checklists by output type | [references/checklists.md](references/checklists.md) |

## Hard rules

- Use real content from the user's source when it exists. Draw placeholders only where none exists.
- One accent colour. Two type families at most.
- Every interactive element has a visible keyboard focus state.
- Text contrast at least 4.5:1 (3:1 for large text).
- Motion respects `prefers-reduced-motion`.
