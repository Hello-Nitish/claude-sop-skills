---
name: pr-triage
description: >
  PR triage: audit open PRs, deep review selected ones, draft and post review comments.
  Args: "all" to review all, PR numbers to focus (e.g. "42 57"), "fr" for French (default English).
  NOT for: batch review by size (pr-review) or issues (issue-triage).
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
effort: medium
tags: [triage, pr, github, review, code-review, superpowers]
---

# PR Triage


## Préconditions

```bash
git rev-parse --is-inside-work-tree
gh auth status
```

Si l'un échoue, stop et expliquer ce qui manque.

---


## Gestion des cas limites

| Situation | Comportement |
|-----------|--------------|
| 0 PRs ouvertes | `Aucune PR ouverte.` + terminer |
| PR en draft | Indiquer dans tableau, skip pour review sauf si sélectionnée explicitement |
| CI inconnu | Afficher `?` dans colonne CI |
| Review agent timeout | Afficher erreur partielle, continuer avec les autres |
| `gh pr diff` vide | Skip cette PR, notifier l'utilisateur |
| PR très large (>5000 additions) | Avertir : "Review partielle, diff tronqué" |
| Collaborateurs API 403/404 | Fallback sur auteurs des 10 derniers PRs mergés |

---


## Map

| Section | Load |
|---|---|
| Quand utiliser | [references/01-quand-utiliser.md](references/01-quand-utiliser.md) |
| Language / Langue | [references/02-language-langue.md](references/02-language-langue.md) |
| Phase 1 — Audit (toujours exécutée) | [references/04-phase-1-audit-toujours-ex-cut-e.md](references/04-phase-1-audit-toujours-ex-cut-e.md) |
| Phase 2 — Deep Review (opt-in) | [references/05-phase-2-deep-review-opt-in.md](references/05-phase-2-deep-review-opt-in.md) |
| Phase 3 — Commentaires (validation obligatoire) | [references/06-phase-3-commentaires-validation-obligato.md](references/06-phase-3-commentaires-validation-obligato.md) |
| Notes | [references/08-notes.md](references/08-notes.md) |
