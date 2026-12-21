## Container Integration

The parallax canvas must fill its container element. Use this pattern:

```javascript
(async () => {
  await new Promise(r => requestAnimationFrame(r)); // wait for layout

  const container = document.getElementById('YOUR_ID');
  if (!container) return;

  const canvas = document.createElement('canvas');
  canvas.style.cssText = 'position:absolute;inset:0;width:100%;height:100%;display:block;';
  container.appendChild(canvas);

  let W = container.offsetWidth;
  let H = container.offsetHeight;

  // ... scene setup using W, H ...

  const ro = new ResizeObserver(() => {
    W = container.offsetWidth;
    H = container.offsetHeight;
    camera.aspect = W / H;
    camera.updateProjectionMatrix();
    renderer.setSize(W, H);
  });
  ro.observe(container);
})();
```

### HTML structure

The container needs `position: relative` (or `absolute`) and a known size. Typical setup inside a project card:

```html
<div class="project-media" id="my-parallax-media">
  <div class="media-placeholder" id="my-parallax"></div>
</div>
```

With CSS:
```css
.project-media { position: relative; overflow: hidden; }
.media-placeholder { position: absolute; inset: 0; width: 100%; height: 100%; }
```

Set `background: transparent` on the media wrapper if the card background should show through the alpha channel.
