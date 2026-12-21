## HTML Template

The template is at `assets/template.html`. It uses placeholders (filled in Step 4) and contains:
- **Top-left**: Tech icon `{{ICON_PATH}}` (80px, a co-located `icon.svg` downloaded from devicon; the whole div is removed when no real tech icon exists)
- **Top-right**: Title `{{TITLE}}` in bold uppercase Inter font (right-aligned)
- **Center**: The diagram image `{{DIAGRAM_SRC}}` (`object-fit: contain`)
- **Bottom-left**: Footer text `{{FOOTER_TEXT}}` (Epilogue font, regular weight), from `config.json`
- **Bottom-center**: Brand wordmark `{{LOGO_PATH}}` (38px height), from `config.json`

The bundled brand asset is `assets/amigoscode-wordmark.svg` (default `logoPath`). Point `config.json` at your own file to rebrand.

Tech icon source to download from (Step 4 tries the variants and stops at the first success). `{{ICON_PATH}}` itself is always the co-located local filename `icon.svg`, never a raw URL:
1. **Devicon `-original`**: `https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/{name}/{name}-original.svg`
2. **Devicon `-plain`**: `https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/{name}/{name}-plain.svg`
3. **No icon (empty fallback)**: if both 404, remove the `<div class="tech-icon">` element entirely. Do not use the brand logo.
