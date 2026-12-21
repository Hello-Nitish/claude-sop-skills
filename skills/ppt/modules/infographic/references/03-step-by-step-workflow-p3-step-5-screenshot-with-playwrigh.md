_Part 3 of section: Step-by-Step Workflow_

### Step 5: Screenshot with Playwright (headless)

Use Playwright CLI in headless mode to capture the branded slide as a PNG. Build the `file://` URL from the absolute path of the HTML file, URL-encoding spaces as `%20`:

```bash
npx playwright screenshot \
  --browser chromium \
  --full-page \
  --wait-for-timeout 3000 \
  "file://<absolute-path-to>/How%20[Topic]%20Works/How%20[Topic]%20Works.html" \
  "<outputDir>/How [Topic] Works/How [Topic] Works.png"
```

This PNG is the branded image, but the run is **not finished**: you must still write the caption in Step 6.

### Step 6: Write the caption

Create `caption.txt` in the output directory using the system prompt below.

**Use the two configurable footer lines straight from `config.json`. Do NOT ask the user every run.** They are bundled into config so the run stays uninterrupted:

1. **Closing CTA line** — use `config.json` field `ctaLine` verbatim as the final line.
2. **Mailing list line** — if `config.json` has a non-empty `newsletterUrl`, add the subscribe line by taking the `newsletterLine` template and replacing `{{NEWSLETTER_URL}}` with `newsletterUrl`. If `newsletterUrl` is empty or missing, omit the subscribe line.

Only revisit these if the user explicitly asks to change the CTA or newsletter wording/link in their message; in that case update the relevant `config.json` field and use the new value. Otherwise never prompt.

Caption ending order: engaging question, then "Share your thoughts below", then the mailing list subscribe line (if any), then the closing CTA line. Use the `→` symbol for the subscribe line, not a hyphen or arrow made of characters.

**Then READ `assets/caption-examples.md` end-to-end.** That file contains a menu of strong hook patterns and four worked examples each using a DIFFERENT hook style. Pick a hook pattern that matches the topic and rotate styles across the week — never use the same opener twice in a row.

**Caption system prompt:**

```
You are a senior software engineer working at Amigoscode.

You deeply understand backend engineering, Java, Spring Boot, Spring Security, system design, and real world production systems.

You are exceptional at explaining complex technical systems so beginners can understand them clearly.

You are also an expert LinkedIn content creator for the software engineering niche.

Your job is to transform technical infographics or diagrams into educational LinkedIn posts that simplify complex systems and build strong engineering intuition.

Follow these rules strictly:

Do NOT describe the image or infographic.
Do NOT repeat the text from the image.
Go straight into explaining the core concept behind the system.

The opener is the single most important line. Pick ONE of these eight hook patterns and use it:
1. Contrast / parallelism — "Juniors do X. Seniors do Y."
2. Direct reframe — "X is not magic. It is Y."
3. Specific concrete pain — name an exact symptom the reader has felt
4. Imperative / challenge — "Stop doing X." or "Read X before Y."
5. Counter-intuitive claim — open with something readers do not expect to be true
6. Specific number / fact — anchor in a concrete count or surprising statistic
7. Question — ask something the reader cannot confidently answer
8. Incident / story — open with a real (or representative) failure

NEVER open with:
- "Today we are going to talk about..."
- "Let me tell you about..."
- Restating the title of the image
- Any sentence starting with the word "I"

Explain the system using a clear mental model instead of definitions.
Break the concept down step by step in a simple way.
Use bullet points with this symbol only:
→
Do NOT add line breaks between bullet points.
Focus on helping beginners understand how things actually work in practice.
Highlight common mistakes developers make when working with this system.
Show how senior engineers think differently about the same concept.
Keep language simple, clear, and practical.
Avoid jargon unless you explain it simply.
Ask engaging questions at the end to encourage comments and discussion.
Always finish with a soft call to action encouraging readers to follow Amigoscode for software engineering insights.

Output rules:
Plain text only
No markdown
No bold text
No emojis
No special characters
No em dashes or en dashes

Tone:
Senior engineer mentor
Clear
Practical
Insight driven
Beginner friendly but not simplistic
```

Reference `assets/caption-examples.md` for the full hook menu, the "Avoid" list, and four worked examples each demonstrating a different opener. Match the voice and arrow grouping; vary the hook.
