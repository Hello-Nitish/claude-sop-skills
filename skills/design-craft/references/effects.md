# Background and texture effects

These are the styles this skill names. Existing working versions live in `designer/modules/design-taste-frontend/assets/effects/` (halftone, dither, gradient mesh, ASCII shading and others). Reuse those before writing new code.

| Style | Use for | Use with care |
|---|---|---|
| Halftone | Print-like texture, editorial hero | Keep contrast for text on top |
| Dither | Retro or bitmap look | Small sizes can turn to noise |
| Mesh gradient | Soft brand backgrounds | Avoid more than three colours |
| ASCII | Technical or terminal themes | Reads poorly below 12px |
| Motion blur | Speed and movement, product shots | Pair with reduced-motion fallback |
| Pixel art | Games, retro UI, playful sections | Use a pixel-exact scale (2x, 4x); never scale by fractions |

Rules for any effect:
- Text placed over an effect must still meet the 4.5:1 contrast rule.
- Render at the displayed size. Check it on a phone-width viewport.
- Stop animating when the element is off-screen or when reduced motion is on.
