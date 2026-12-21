---
name: bencho
description: "Free MIT interactive React blocks and UI sounds from bencho.dev: toast stack, wake slider, signature pad, rolling counter, voice note, image compare, carousel (43 blocks, 30 sounds). Use to add one micro-interaction block via the shadcn registry. NOT for Pro-only blocks."
---

# Bencho blocks

Each block is a folder: component, stylesheet and a README listing its props. Colours use `--bencho-` variables, so the host theme is untouched.

## Steps
1. Find the block in [references/blocks.md](references/blocks.md); read its README in `blocks/<name>/`.
2. Add it: `npx shadcn@latest add https://bencho.dev/r/<name>.json`, or copy `blocks/<name>` into `src/components/` and install `framer-motion lucide-react`.
3. Import `tokens.css` once. Sounds are in `sounds/` if the block plays one.
4. Respect reduced motion and keyboard use; check the block with `/knobs` or `/designer audit`.

Source: https://bencho.dev and https://github.com/cabralorenzo/bencho (MIT, see LICENSE). Some blocks are marked Pro on the site and are not in this repo.
