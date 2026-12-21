## Phase 3 — Commentaires (validation obligatoire)

### Génération des drafts

Pour chaque PR reviewée, générer un commentaire GitHub en utilisant le template `templates/review-comment.md`.

**Règles** :
- Langue : **anglais** (audience internationale)
- Ton : professionnel, constructif, factuel
- Toujours inclure au moins 1 point positif
- Citer les lignes de code quand pertinent (format `file.rs:42`)

### Affichage et validation

**Afficher TOUS les commentaires draftés** au format :

```
---
### Draft — PR #{num}: {title}

{commentaire complet}

---
```

Puis demander validation via `AskUserQuestion` :

```
question: "Ces commentaires sont prêts. Lesquels voulez-vous poster ?"
header: "Poster"
multiSelect: true
options:
  - label: "Tous ({N} commentaires)"
    description: "Poster sur toutes les PRs reviewées"
  - label: "PR #{x} — {title_truncated}"
    description: "Poster uniquement sur cette PR"
  - label: "Aucun"
    description: "Annuler — ne rien poster"
```

(Générer une option par PR + "Tous" + "Aucun")

### Posting

Pour chaque commentaire validé :

```bash
gh pr comment {num} --body-file - <<'REVIEW_EOF'
{commentaire}
REVIEW_EOF
```

Confirmer chaque post : `✅ Commentaire posté sur PR #{num}: {title}`

Si "Aucun" → `Aucun commentaire posté. Workflow terminé.`

---

