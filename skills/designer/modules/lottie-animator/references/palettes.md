## Palettes

Nine palettes share seven roles — `bg` (the ground, stored as `meta.tc`), `surface`,
`ink`, `muted`, `accent`, `on_accent`, `support` — and tests hold each to its contrast
ratios: `paper`, `night`, `dusk`, `harbor`, `citrus`, `berry`, `forest`, `mono`, `sky`.
Write against roles and every palette works; one accent per composition; `support` is
for masses, never a thin line on the ground.

- **A brand:** add a dict with the same seven roles to `PALETTES` and check the ratios.
- **An existing file** (from LottieFiles, a designer, anywhere):
  `python3 scripts/recolor.py in.json --list` prints every colour with its uses and
  layers; then `--map "#FF5A5F=#C8522B" -o out.json` for each role. It covers static and
  animated paint, gradient stops, and solid layers.
- **A `.lottie` (dotLottie):** `lottie_lint.py` and `recolor.py` read it directly;
  `python3 scripts/dotlottie.py unpack in.lottie -o out/` before rendering, and
  `dotlottie.py pack a.json -o a.lottie` when the host ships dotLottie.
- **Dark mode:** render on every ground the host uses. Ink drawn on a ground of the
  same value is not low contrast, it is invisible, and only the render shows it.
