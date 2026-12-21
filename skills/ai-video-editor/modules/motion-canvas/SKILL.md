---
name: motion-canvas
description: Motion Canvas framework reference covering project setup, core concepts (generators, signals, refs, scene hierarchy, timing, utilities), and 2D components (shapes, paths, text, media, layout, camera, transitions, custom components). Use when building or editing Motion Canvas scenes.
---


# Motion Canvas

## Base Scene Template

```ts
import {makeScene2D} from '@motion-canvas/2d';

export default makeScene2D(function* (view) {

});
```

## Generator Functions & Animation Flow

- `function*` defines a generator function
- `yield` pauses until next frame
- `yield*` delegates to another generator (composition)

```ts
export default makeScene2D(function* (view) {
  const circle = createRef<Circle>();
  view.add(<Circle ref={circle} width={100} height={100} fill={'red'} />);

  yield* circle().position.x(300, 1);
  yield* circle().position.x(-300, 1);
});
```

**Reusable animation pattern:**
```ts
function* flicker(circle: Circle, duration: number): ThreadGenerator {
  const colors = ['#e13238', '#e6a700', '#99C47A'];
  for (const color of colors) {
    circle.fill(color);
    yield* waitFor(duration);
  }
}
yield* flicker(myCircle(), 0.5);
```

## Save / Restore State

```ts
circle().save(); // synchronous: snapshots the current state
yield* all(circle().position.x(300, 1), circle().scale(2, 1));
yield* circle().restore(1); // Animate back to saved state
```

## Time Events & Waiting

```ts
import {waitFor, waitUntil, useDuration} from '@motion-canvas/core';

yield* waitFor(2);                    // Wait 2 seconds
yield* waitUntil('voice-line-2');     // Wait for named event
const dur = useDuration('segment');   // Get event duration
```

## Filters

```ts
import {blur, brightness, grayscale, sepia, contrast, saturate, hue, invert} from '@motion-canvas/2d';

<Rect filters={[blur(5), brightness(1.5)]} />
yield* rect().filters([blur(0), grayscale(1)], 1); // Animated
```

See [Filters](references/FILTERS.md) for full details.

## Gradients

```ts
import {Gradient} from '@motion-canvas/2d';

const grad = new Gradient({
  type: 'linear',
  from: [-100, 0], to: [100, 0],
  stops: [{offset: 0, color: '#e13238'}, {offset: 1, color: '#68ABDF'}],
});
<Rect fill={grad} />
```

See [Gradients](references/GRADIENTS.md) for radial and conic types.

## Text Rendering

See [Txt](references/TXT.md) for full details.

```ts
<Txt text={'Hello World'} fontSize={64} fill={'#ffffff'} textWrap={true} />
```

## Advanced Patterns

**Conditional:** `if (cond()) yield* a(); else yield* b();`
**Reactive:** `<Circle fill={() => val() > 150 ? 'red' : 'blue'} />`
**State machines:** `while/switch` pattern with enum states


## Map

| Section | Load |
| :--- | :--- |
| Signals System | [references/01-signals-system.md](references/01-signals-system.md) |
| References (Refs) | [references/02-references-refs.md](references/02-references-refs.md) |
| Scene Hierarchy | [references/03-scene-hierarchy.md](references/03-scene-hierarchy.md) |
| Utilities | [references/04-utilities.md](references/04-utilities.md) |
| Shape Components | [references/05-shape-components.md](references/05-shape-components.md) |
| Path Components | [references/06-path-components.md](references/06-path-components.md) |
| Custom Components | [references/07-custom-components.md](references/07-custom-components.md) |
| Scene Transitions | [references/08-scene-transitions.md](references/08-scene-transitions.md) |
| References | [references/09-references.md](references/09-references.md) |
