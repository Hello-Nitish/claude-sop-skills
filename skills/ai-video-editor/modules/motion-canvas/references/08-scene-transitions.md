## Scene Transitions

```ts
import {slideTransition, fadeTransition, Direction, Origin} from '@motion-canvas/core';
yield* slideTransition(Direction.Left);
```

**All transitions** (from `@motion-canvas/core`):
- `slideTransition(Direction.Left, duration?)` — slide in from a direction (or `slideTransition(Origin.TopLeft)` to slide in from a corner)
- `fadeTransition(duration?)` — cross-fade
- `zoomInTransition(area, duration?)` — zoom into a BBox area
- `zoomOutTransition(area, duration?)` — zoom out from a BBox area
- `waitTransition(duration?)` — wait without visual transition

**Directions:** `Direction.Top`, `Bottom`, `Left`, `Right`. For diagonals, pass an `Origin` (`Origin.TopLeft`, `Origin.BottomRight`, …).

Add the new scene's content **before** `yield* slideTransition(...)`; otherwise it pops in after the transition.

**Custom:**
```ts
import {createSignal, useTransition} from '@motion-canvas/core';
const progress = createSignal(0);
// useTransition returns a function that ENDS the transition. It is not a generator.
const endTransition = useTransition(
  ctx => { ctx.globalAlpha = progress(); }, // before the current scene renders
  ctx => { /* before the previous scene renders */ },
);
yield* progress(1, 0.6);
endTransition();
```
