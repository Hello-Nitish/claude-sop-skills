## Layer Factory

```javascript
function makeLayer(tex, pw, ph, [bx, by, bz], parallaxAmt, order) {
  const geo  = new THREE.PlaneGeometry(pw, ph);
  const mat  = new THREE.MeshBasicMaterial({
    map: tex, transparent: true, depthWrite: false, depthTest: false,
  });
  const mesh = new THREE.Mesh(geo, mat);
  mesh.position.set(bx, by, bz);
  mesh.renderOrder      = order;
  mesh.userData.base    = [bx, by, bz];
  mesh.userData.pFactor = parallaxAmt;
  scene.add(mesh);
  return mesh;
}
```

### Parameters

| Param | Meaning |
|-------|---------|
| `pw` | Plane width in world units |
| `ph` | Plane height — always compute as `pw / aspectRatio` to preserve proportions |
| `[bx, by, bz]` | Base position (x = horizontal, y = vertical, z = depth) |
| `parallaxAmt` | How far the layer shifts per unit of mouse movement |
| `order` | `renderOrder` — lower draws first (back), higher draws last (front) |

After creating layers, assign scroll parallax factors via `userData`:

```javascript
layer.userData.scrollFX = 0;   // horizontal scroll drift (negative = left, positive = right)
layer.userData.scrollFY = 0;   // vertical scroll drift (positive = upward)
```

### Material rules
- `transparent: true` — required so PNG alpha works
- `depthWrite: false` + `depthTest: false` — prevents z-fighting between overlapping transparent planes
- `renderOrder` — explicitly controls draw order independent of z position

### Parallax factor guidelines

| Layer role | parallaxFactor | renderOrder |
|------------|---------------|-------------|
| Background | ~0.04–0.08 | 0 |
| Midground | ~0.15–0.25 | 1 |
| Foreground | ~0.30–0.45 | 2 |

More layers can be added by continuing the pattern. Larger `parallaxFactor` = more movement = feels closer.
