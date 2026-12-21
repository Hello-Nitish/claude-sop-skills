_Part 2 of section: Step-by-Step Workflow_

### Step 4: Create the branded HTML

Read the template from `SKILL_DIR/assets/template.html` and create a copy in the output directory, replacing the placeholders:
- `{{TITLE}}`: the topic title, ALL CAPS. Keep it SHORT so it fits on one line next to the icon (see title rules below)
- `{{DIAGRAM_SRC}}`: the raw diagram filename (relative to the HTML file, so just the filename works)
- `{{DIAGRAM_ALT}}`: the topic name
- `{{FOOTER_TEXT}}`: `footerText` from `config.json`
- `{{LOGO_PATH}}`: `logoPath` from `config.json` (use the absolute path so the screenshot can resolve it)
- `{{ICON_PATH}}`: the tech icon (see below)

Icon rules (deterministic: download a REAL tech icon to a local file, or show no icon):

The icon MUST be an actual file sitting next to the HTML. Do NOT put a raw remote URL or a guessed bare filename in `{{ICON_PATH}}` — remote URLs 404 on wrong slugs or load too slowly for the screenshot, and a guessed filename that was never downloaded is a dead link. Both render a blank icon.

1. **Identify the devicon slug** for the topic's technology (e.g. `docker`, `kubernetes`, `java`, `postgresql`, `redis`, `python`, `react`, `apachekafka`). Devicon naming is exact, so use the real slug. For generic/comparison topics with no specific technology, skip to step 4 (no icon).
2. **Download the icon into the output folder** as `icon.svg`, trying the `-original` then `-plain` devicon variant and stopping at the first success. `curl -f` fails on 404, so chain with `||`:

   ```bash
   ICON="<outputDir>/How [Topic] Works/icon.svg"
   NAME="docker"   # the exact devicon slug
   curl -fsSL "https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/${NAME}/${NAME}-original.svg" -o "$ICON" \
     || curl -fsSL "https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/${NAME}/${NAME}-plain.svg" -o "$ICON" \
     || rm -f "$ICON"
   ```

3. **Verify** the file exists and is non-empty (`test -s "$ICON"`). If it is empty or was not downloaded, treat it as no icon (step 4).
4. **No icon found (fallback is EMPTY):** do not substitute the brand logo or any placeholder. Remove the entire `<div class="tech-icon">...</div>` element from the HTML so the slot is blank. The diagram still leads with its intro blurbs; an empty top-left is fine.
5. **If an icon WAS downloaded**, set `{{ICON_PATH}}` to the co-located filename `icon.svg`. Since it lives next to the HTML, the `file://` screenshot always resolves it. Keep the `<div class="tech-icon">` element.

Title rules:
- **If the full "HOW X WORKS" title is long (more than ~16 characters) and would collide with the icon, SHORTEN the on-image title instead of removing the icon.** Trim filler words: drop "HOW" and "WORKS/WORK" and any redundant words, keeping only the core subject so it fits on one line next to the icon.
- Examples: "HOW JAVA VIRTUAL THREADS WORK" → "VIRTUAL THREADS"; "HOW KUBERNETES SCHEDULING WORKS" → "K8S SCHEDULING"; "JAVA PASS BY VALUE VS REFERENCE" → "PASS BY VALUE"; "10 AI TERMS EVERY DEV MUST KNOW" → "AI TERMS".
- The icon often already conveys the technology, so the shortened title does not need to repeat it (a Java icon plus "VIRTUAL THREADS" reads cleanly).
- Short titles like "HOW SSH WORKS" or "HOW DOCKER WORKS" already fit and need no shortening.
- The **folder name** always uses the full "How [Topic] Works" form. Only the on-image `{{TITLE}}` is shortened.

Save as `<outputDir>/How [Topic] Works/How [Topic] Works.html`.
