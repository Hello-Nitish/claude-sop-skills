---
name: threejs-parallax
description: Creates a 2.5D parallax effect using Three.js with layered transparent PNG assets on PlaneGeometry. Use when adding parallax scenes, layered product imagery, interactive media placeholders, or when the user mentions "parallax", "2.5D", "depth effect", or "layered images" in a project card or media container.
---


# Three.js 2.5D Parallax Effect

Renders stacked transparent PNGs on separate Three.js planes with mouse-driven parallax and scroll-driven layer motion. Background layers move least, foreground most. Layers can also drift on scroll (left/right/up) for added dynamism.

## Quick Start

1. Give the container element a unique `id`
2. Add a `<script type="module">` that builds the scene inside it
3. Define layers back-to-front with increasing `parallaxFactor` and `renderOrder`

## Import

```html
<script type="module">
import * as THREE from 'https://esm.sh/three@0.162.0';
```


## Map

| Section | Load |
| :--- | :--- |
| Scene Setup | [references/01-scene-setup.md](references/01-scene-setup.md) |
| Texture Loading | [references/02-texture-loading.md](references/02-texture-loading.md) |
| Layer Factory | [references/03-layer-factory.md](references/03-layer-factory.md) |
| Layer Configuration | [references/04-layer-configuration.md](references/04-layer-configuration.md) |
| Mouse Tracking & Parallax Motion | [references/05-mouse-tracking-parallax-motion.md](references/05-mouse-tracking-parallax-motion.md) |
| Scroll-Driven Layer Motion | [references/06-scroll-driven-layer-motion.md](references/06-scroll-driven-layer-motion.md) |
| Container Integration | [references/07-container-integration.md](references/07-container-integration.md) |
| Checklist for Adding a New Parallax Scene | [references/08-checklist-for-adding-a-new-parallax-scen.md](references/08-checklist-for-adding-a-new-parallax-scen.md) |
