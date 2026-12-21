---
name: designer
description: 'UI/UX design director and interaction orchestrator: anti-slop floor rules, UI/UX Pro Max (80 styles, 194 palettes, 74 font pairings), modern web guidance, motion suite, React 19, shadcn/ui v4, UI component libraries (shadcn, Kibo, Watermelon, Bencho, Animate UI), 2.5D Three.js parallax, and Vercel a11y audit.'
argument-hint: "[component|landing|dashboard|audit|motion|parallax] [target]"
---

# 🎨 Designer — Master UI/UX & Interaction Director

Orchestrates 30+ specialized visual, motion, and platform modules via **lazy routing** — load ONLY the archetype and modules matching your UI surface. Every module is callable from any task: pick its category in [references/03](references/03-lazy-module-directory-modules-read-only.md), then open only its SKILL.md.

---

## 🚦 Step 2: Mandatory Floor Rules (Every UI Task)

1. **Query Platform Primitives FIRST**: Run `npx -y modern-web-guidance@latest search "<topic>"` before coding custom HTML/CSS/JS modals (`<dialog>`), popovers (`popover="auto"`), tooltips (`anchor-name`), container queries (`@container`), or View Transitions.
2. **Ban AI Template Slop ([`hallmark`](modules/hallmark/SKILL.md))**: No default purple gradients, generic card soup, uniform rounded boxes, or unstyled hardcoded hex colors — declare all tokens at `:root` / Tailwind `@theme`. Pick **1 bold idea** and **1 explicit archetype** (*Minimalist Swiss, Warm Editorial, Retro-Futuristic, Neobrutalist, Dark Glassmorphic, Technical DevTool*).
3. **Verify Live Design Intelligence (`ui-ux-pro-max`)**: When picking styles/palettes/fonts, query the local intelligence engine instead of guessing:
   ```powershell
   python "$HOME/.claude/skills/designer/modules/ui-ux-pro-max/scripts/search.py" "<product> <industry>" --design-system -p "Project"
   ```
4. **A11y, Save Point & Performance Gate**: Before sweeping UI redesigns, create a [`/version-control save`](../version-control/SKILL.md) checkpoint for instant 1-prompt rollback. Enforce `:focus-visible`, icon `aria-label`, semantic `<button>`/`<label>`, `prefers-reduced-motion`, `transform`/`opacity`-only animation, explicit `<img>` dimensions, and extreme-input stress testing (`design-break-ui`).

---

## Map

| Section | Load |
|---|---|
| ⚡ Step 1: Fast-Path Archetype Router | [references/01-step-1-fast-path-archetype-router.md](references/01-step-1-fast-path-archetype-router.md) |
| 🧭 Lazy Module Directory (`modules/` — Read Only What Fits) | [references/03-lazy-module-directory-modules-read-only.md](references/03-lazy-module-directory-modules-read-only.md) |

Module index (name, use, size): [modules/INDEX.md](modules/INDEX.md)
