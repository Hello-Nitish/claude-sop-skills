## Checklist for Adding a New Parallax Scene

1. Prepare transparent PNG assets (use `sips -g pixelWidth -g pixelHeight` to get dimensions)
2. Compute aspect ratio for each: `width / height`
3. Add unique `id` to the container div
4. Add `<script type="module">` block following the pattern above
5. Define layers back-to-front with increasing `parallaxFactor` and `renderOrder`
6. Assign `scrollFX` / `scrollFY` on each layer for scroll-driven drift (set to `0` for no scroll motion)
7. Add `updateScrollProg()` listener and use `smoothScrollProg` in the animate loop
8. Set both `renderer.outputColorSpace` and each `tex.colorSpace` to `THREE.SRGBColorSpace`
9. Test mouse interaction — adjust `parallaxFactor` values and positions as needed
10. Test scroll interaction — scroll past the section and verify layers drift subtly in the intended directions
