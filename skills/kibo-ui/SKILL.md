---
name: kibo-ui
description: "Composable shadcn/ui components from Kibo UI (MIT): dropzone, color picker, gantt, kanban, code block, QR code, video player, calendar, tree, ticker. Use when a shadcn/ui project needs one; install with `npx kibo-ui@latest add <name>`. NOT for non-shadcn projects."
---

# Kibo UI

Copy-in components: the CLI adds each component's source to the project (default `@/components/kibo-ui/`), so you own and edit it. Only CSS-variable shadcn/ui is supported.

## Steps
1. Check the project has shadcn/ui (`components.json`, CSS variables). If not, run `npx shadcn@latest init` first.
2. Pick the component in [references/components.md](references/components.md). Source for reading is in `components/<name>/index.tsx`.
3. Install: `npx kibo-ui@latest add <name>`, or `npx shadcn@latest add @kibo-ui/<name>`.
4. Import from `@/components/kibo-ui/<name>` and compose the parts (components are built to be composed).
5. Check keyboard and focus, dark mode and small widths before finishing (see `/designer audit`).

Source: https://www.kibo-ui.com and https://github.com/shadcnblocks/kibo (MIT, see LICENSE.md).
