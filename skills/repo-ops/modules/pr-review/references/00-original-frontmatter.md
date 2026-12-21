## Original frontmatter (full trigger corpus, kept for reference)

```yaml
name: pr-review
description: >
  Batch review open pull requests in increasing order of complexity (XS → S → M → L).
  For each PR: verifies state (conflicts, CLA, CI checks), reads the full diff, analyzes code in context,
  and presents a structured summary with links and recommendations. Never merges without explicit user confirmation.
  Args: "triage" to run triage first, "from:<num>" to resume from a PR, "fr" for French (default English).
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Write
  - AskUserQuestion
tags: [review, pr, github, code-review, superpowers]
```
