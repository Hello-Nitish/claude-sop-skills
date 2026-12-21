## Asking the reviewer questions

Ask what only the reviewer can decide as a question block. Answers come back at the top of their feedback ("Answers to your questions", then "Unanswered").

```markdown
:::question
Where should we keep the edit that loses a sync conflict?

When two devices edit one note offline, the later save wins and the other is lost. Local storage keeps it with no server work.

- [ ] Nowhere — silent loss, as today
- [ ] Local only, purged after 30 days — cheap
- [ ] Server-side per user — survives reinstall, needs a retention policy

Recommended: Local only, purged after 30 days
:::
```

- `:::question` picks one choice, `:::question-multi` any number, `:::question-text` free text (so does a block with no choices).
- The first line is the question; the lines after it are context. Never send a bare question: the reviewer switches in cold, thinks at the level of the product, and does not know what you know.
  - Say what the choice affects, what you know or tried, and why you recommend it, so they can decide without opening anything else.
  - Be terse: one to three short sentences, plain words, no jargon or internal names.
  - Add a screenshot (`![alt](path)`) for anything visual.
  - Link a file that shows it better (a plan, a mock): `[the mock](mock.html)`. In the Inbox, attach it too; the link opens it beside the thread.
- Choices: `- [ ] label`, optionally `- [ ] label — why`, in natural order. The reviewer can also answer "Other", add a note, or skip.
- `Recommended: <label>` marks yours (`A, B and C` on `:::question-multi`); other text is one more answer, tagged Recommended. Never move yours first.
- Ask only what you cannot decide alone, about 8 a round. Do not ask rhetorical questions or questions the codebase answers.
- `- [x]` marks a settled choice. On resubmit, check the chosen answer, or drop the block and state the decision in prose.
- Leave blank lines between the parts so the block reads well on GitHub.
- Each answer comes back under its question (`### Q2. <question> (line N)`) as `Answer: <choice>`, marked `(your recommendation)` when the reviewer took yours, or as `Other: …`, free text in a quote, or `Skipped`, plus any `Note:`. A question you marked `- [x]` is settled and only comes back if the reviewer changed it or added a note.
- In the Inbox, withdraw your own questions that are still open (read_thread state `open` or `picked`) as the thread moves on: when a newer message replaces them, makes them moot or follows up on them, name them in `supersedes` (or a `Replaces:` line) so they stop keeping the thread at the top of the person's list.
