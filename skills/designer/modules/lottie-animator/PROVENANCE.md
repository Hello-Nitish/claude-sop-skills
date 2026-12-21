# Provenance: lottie-animator

- Upstream: https://github.com/obeskay/lottie-animator-skill @ f8ed935, path `skills/lottie-animator`
- Pulled: 2026-12-07 (found via mcpmarket.com design-tools, free listing)
- License: MIT
- Scripts copied as data; none were run during install.
- Local changes: description shortened (576 -> under 300 chars) for the skill-list budget; `## Palettes` section moved verbatim to references/palettes.md (0 lines lost) to keep SKILL.md under 14 KB.
- Link repair: references/examples.md pointed at the repo-root examples/ (../../../examples/); repointed to this skill's own examples/ (../examples/).
- Upstream `examples` and `scripts` in the skill folder are git symlinks to the repo root (Windows checks them out as text stubs); replaced with real copies of repo-root examples/ and scripts/ plus package.json (needed by scripts/render.mjs after `npm install`).
