## Scroll-Driven Layer Motion

Adds subtle per-layer drift as the section scrolls through the viewport, making the page feel more dynamic. Each layer can move independently on X and/or Y based on scroll progress.

### Scroll Progress Tracking

Requires a reference to the media container element (`mediaEl`) to compute how far through the viewport the section has scrolled.

```javascript
let scrollProg = 0, smoothScrollProg = 0;

function updateScrollProg() {
  const rect = mediaEl.getBoundingClientRect();
  const vh   = window.innerHeight;
  const mid  = rect.top + rect.height * 0.5;
  scrollProg = (vh * 0.5 - mid) / (vh * 0.5 + rect.height * 0.5);
  scrollProg = Math.max(-1.4, Math.min(1.4, scrollProg));
}

window.addEventListener('scroll', updateScrollProg, { passive: true });
updateScrollProg();
```

`scrollProg` ranges from **−1** (section fully below viewport center) through **0** (centered) to **+1** (section above center). Clamped to ±1.4 to allow slight overshoot for a natural feel.

### Assigning Scroll Factors

After creating layers, set `scrollFX` (horizontal) and `scrollFY` (vertical) on each:

```javascript
bgLayer.userData.scrollFX     =  0.00; bgLayer.userData.scrollFY     =  0.06;
personLayer.userData.scrollFX = -0.55; personLayer.userData.scrollFY =  0.00;  // drifts left
tayaLayer.userData.scrollFX   =  0.55; tayaLayer.userData.scrollFY   =  0.00;  // drifts right
walletLayer.userData.scrollFX =  0.00; walletLayer.userData.scrollFY =  0.36;  // floats up
```

### Scroll factor guidelines

| Motion intent | scrollFX | scrollFY |
|---------------|----------|----------|
| Subtle background drift | 0 | ~0.04–0.08 |
| Character drifts left | −0.3 to −0.6 | 0 |
| Character drifts right | +0.3 to +0.6 | 0 |
| Object floats upward | 0 | +0.2 to +0.4 |
| No scroll motion | 0 | 0 |

Negative `scrollFX` moves the layer leftward as the section scrolls up; positive moves it rightward. Positive `scrollFY` moves the layer upward.

### Updated Animate Loop

The animate loop must lerp `smoothScrollProg` and add scroll offsets alongside mouse parallax:

```javascript
function animate() {
  requestAnimationFrame(animate);
  cX += (tX - cX) * 0.065;
  cY += (tY - cY) * 0.065;
  smoothScrollProg += (scrollProg - smoothScrollProg) * 0.06;

  camera.rotation.y = cX * 0.035;
  camera.rotation.x = cY * 0.025;

  for (const layer of layers) {
    const [bx, by] = layer.userData.base;
    const f  = layer.userData.pFactor;
    const sx = layer.userData.scrollFX || 0;
    const sy = layer.userData.scrollFY || 0;
    layer.position.x = bx + cX * f + sx * smoothScrollProg;
    layer.position.y = by + cY * f + sy * smoothScrollProg;
  }

  renderer.render(scene, camera);
}
animate();
```

### Scroll motion key values

| Value | Purpose | Tune for |
|-------|---------|----------|
| `0.06` | Scroll lerp smoothing | Lower = smoother/laggier, higher = tighter tracking |
| `±1.4` | scrollProg clamp | Allows slight overshoot beyond the centered range for softer edges |
