_Part 2 of section: Phase 4: Generate the HTML Dashboard_

### Dashboard Section Order (7 sections)

The report follows this exact section order. Each section builds on the previous
one — the flow moves from "what happened" through "why" to "what to do about it":

1. **The story in the data** — An editorial narrative paragraph (Playfair Display
   serif, ~26px) that tells the headline finding in prose. Not bullet points — a
   real paragraph that reads like the opening of an article. Alongside it, a KPI
   sidebar with 3 key metrics (the top denial percentage, the overall revision
   rate, and the number of distinct denial categories found). Use an amber inline
   highlight on the most striking number in the narrative.

2. **Why plans get denied** — The taxonomy as a ranked list. Each row: rank number
   (mono), category label, a thin 4px progress bar (top item in amber-500, rest
   in slate-300), percentage (mono), and for the top entries, a real italic quote
   from the data below the label. Show the top 10 categories or however many the
   data supports (minimum 5).

3. **How expectations evolved** — One card per natural time period. Each card has:
   the period name in serif, a theme phrase in colored uppercase (different color
   per period to show progression), a description paragraph, and a stat line at
   the bottom (e.g., "X denials · Y narrative requests"). If the data spans less
   than 3 distinct periods, use 2 cards or even a single card with internal
   progression noted.

4. **What works vs what doesn't** — Two side-by-side cards. Left: green-tinted
   (emerald-50/50 bg, emerald-100 border) with traits of plans that succeed for
   this reviewer. Right: red-tinted (rose-50/50 bg, rose-100 border) with what
   agents keep getting wrong. Both derived from the reduction analysis. Bulleted
   with small colored dots. 5-8 items per card.

5. **The actionable output** — The diagnostic payoff. Opens with a Playfair
   Display narrative sentence stating how many prompt instructions were derived
   and what estimated percentage of denials they address (use the real calculated
   percentage from Phase 3, not a generic number). Then the top 3 most impactful
   improvements as numbered items, each with an amber number, bold title, and
   one-line description. This section bridges the analysis and the full prompt
   that follows.

6. **Your most-used phrases** — Grid of chips (2-col mobile, 3-col desktop). Each
   chip: monospace quoted phrase on the left, frequency count on the right. White
   bg, slate-200 border, rounded-12px. Show 9-12 of the most recurring phrases
   found. These should be the reviewer's actual words — their verbal fingerprint.

7. **The corrective prompt** — Dark panel (slate-900 bg, white text, rounded-3xl,
   shadow-xl). Opens with a Playfair intro sentence about the instructions. Then
   a dark code block (slate-800/80 bg, amber-200 monospace text) containing the
   full numbered prompt instructions from Phase 3. Include a copy-to-clipboard
   button that works (JS included). Below the code block: a gradient glow card
   (indigo-to-purple blurred halo behind a white card) with a closing message
   that these instructions are personal — derived from the user's own feedback,
   their own language, their own standards.
