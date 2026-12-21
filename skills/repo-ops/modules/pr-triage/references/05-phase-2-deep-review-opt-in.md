## Phase 2 — Deep Review (opt-in)

### Sélection des PRs

**Si argument passé** :
- `"all"` → toutes les PRs externes
- Numéros (`"42 57"`) → uniquement ces PRs
- Pas d'argument → proposer via `AskUserQuestion`

**Si pas d'argument**, afficher :

```
question: "Quelles PRs voulez-vous reviewer en profondeur ?"
header: "Deep Review"
multiSelect: true
options:
  - label: "Toutes les externes"
    description: "Review {N} PRs externes avec agents code-reviewer en parallèle"
  - label: "Problématiques uniquement"
    description: "Focus sur les {M} PRs à risque (CI dirty, trop large, overlaps)"
  - label: "Prêtes uniquement"
    description: "Review {K} PRs prêtes à merger"
  - label: "Passer"
    description: "Terminer ici — juste l'audit"
```

**Note sur les drafts** :
- Les PRs en draft sont EXCLUES des options "Toutes les externes" et "Prêtes uniquement"
- Les PRs en draft sont INCLUSES dans "Problématiques uniquement" (car elles nécessitent attention)
- Pour reviewer un draft : taper son numéro explicitement (ex: `42`)

Si "Passer" → fin du workflow.

### Exécution des Reviews

Pour chaque PR sélectionnée, lancer un agent `code-reviewer` via **Task tool en parallèle** :

```
subagent_type: code-reviewer
model: sonnet
prompt: |
  Review PR #{num}: "{title}" by @{author}

  **Metadata**: +{additions}/-{deletions}, {changedFiles} files ({size_label})
  **CI**: {ci_status} | **Reviews**: {existing_reviews} | **Draft**: {isDraft}

  **PR Body**:
  {body}

  **Diff**:
  {gh pr diff {num} output}

  Apply core code review standards and `/superpowers` principles:
  - Anti-Sycophancy & Evidence: Verify claims against the actual diff and codebase; don't rubber-stamp.
  - Correctness & Edge Cases: Test failure paths, boundaries, and null/empty handling.
  - Backward Compatibility & SemVer: Ensure no breaking API changes unless explicitly intended.
  - Error Handling: Explicit errors, context propagation, no unhandled panics or silent swallows.
  - If reviewing an RTK repository, also verify:
    - LazyLock<Regex> for fixed patterns reused across calls
    - anyhow::Result + .context() (no unwrap())
    - Fallback to raw command on filter failure
    - Exit code propagation
    - Token savings ≥20% in tests with real fixtures
    - No async/tokio dependencies

  Return structured review:
  ### Critical Issues 🔴
  ### Important Issues 🟡
  ### Suggestions 🟢
  ### What's Good ✅

  Be specific: quote the file:line, explain why it's an issue, suggest the fix.
```

Récupérer le diff via :
```bash
gh pr diff {num}
gh pr view {num} --json body,title,author -q '{body: .body, title: .title, author: .author.login}'
```

Agréger tous les rapports. Afficher un résumé après toutes les reviews.

---

