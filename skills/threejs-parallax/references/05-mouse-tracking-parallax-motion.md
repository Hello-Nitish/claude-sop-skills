## Mouse Tracking & Parallax Motion

```javascript
let tX = 0, tY = 0, cX = 0, cY = 0;

document.addEventListener('mousemove', e => {
  tX =  (e.clientX / window.innerWidth  - 0.5) * 2;
  tY = -(e.clientY / window.innerHeight - 0.5) * 2;
});

function animate() {
  requestAnimationFrame(animate);

  cX += (tX - cX) * 0.065;
  cY += (tY - cY) * 0.065;

  camera.rotation.y = cX * 0.035;
  camera.rotation.x = cY * 0.025;

  for (const layer of layers) {
    const [bx, by] = layer.userData.base;
    const f        = layer.userData.pFactor;
    layer.position.x = bx + cX * f;
    layer.position.y = by + cY * f;
  }

  renderer.render(scene, camera);
}
animate();
```

### Key values

| Value | Purpose | Tune for |
|-------|---------|----------|
| `0.065` | Lerp smoothing factor | Lower = more lag/smooth, higher = snappier |
| `0.035` | Camera Y rotation multiplier | Perspective lean amount (horizontal) |
| `0.025` | Camera X rotation multiplier | Perspective lean amount (vertical) |
