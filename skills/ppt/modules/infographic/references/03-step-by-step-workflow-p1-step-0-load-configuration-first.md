## Step-by-Step Workflow

### Step 0: Load configuration (first-run onboarding)

Read `SKILL_DIR/config.json`.

**If `config.json` does NOT exist**, this is the first run. Use the Ask tool to collect branding from the user, then write `config.json`. Ask for:

1. **Footer text**: the URL or text shown at the bottom-left of every infographic. Default: `www.amigoscode.com`.
2. **Logo path**: path to an SVG or PNG wordmark shown bottom-center. Default: `assets/amigoscode-wordmark.svg` (the bundled logo). The user can point this at their own file.

Then write `SKILL_DIR/config.json`:

```json
{
  "footerText": "<their footer text>",
  "logoPath": "<their logo path>",
  "outputDir": "~/infographics"
}
```

`outputDir` is where infographics are saved. Keep its default unless the user asks to change it.

**If `config.json` exists**, load it and use `footerText`, `logoPath`, and `outputDir` throughout the workflow below.

### Step 1: Create the output directory

```bash
mkdir -p "<outputDir>"/"How [Topic] Works"
```

### Step 2: Fill in the prompt template

Take the user's topic and fill in every `[placeholder]` in the prompt template below. Think carefully about:
- **Technical accuracy** — the audience is mid-to-senior Java/backend developers
- **Interview relevance** — concepts should be things engineers discuss in system design interviews
- **Visual clarity** — each "Draw" description must be a specific scene with boxes, arrows, labels — not just an icon name

### Step 3: Generate the diagram image

Use the bundled `generate-diagram.ts` script which sends **all reference images** to Gemini in a single request, giving it maximum context for style-matching. Run from `SKILL_DIR/assets` and pass every reference image with `--ref`:

```bash
cd "SKILL_DIR/assets" && npx tsx generate-diagram.ts \
  --ref reference-rate-limiting.jpeg \
  --ref reference-linux-processes.jpeg \
  --ref reference-kafka.jpeg \
  --prompt "<your filled-in prompt>" \
  --output "<outputDir>/How [Topic] Works/How [Topic] Works Raw.png"
```

The script reads `GEMINI_API_KEY` from your environment, falling back to a `.env` file in the repo root (see Prerequisites).

**Reference images** (all in `SKILL_DIR/assets/`):
- `reference-rate-limiting.jpeg`: "How Rate Limiting Works" diagram
- `reference-linux-processes.jpeg`: "How Linux Processes Work" diagram
- `reference-kafka.jpeg`: "How Kafka Works" diagram

All three are passed as visual context so Gemini can see the exact hand-drawn style, layout structure, colour usage, and illustration quality to replicate.

Note: Gemini may save as `.jpg` instead of `.png`. That is fine, just use whatever extension it produces for the HTML template `src`.
