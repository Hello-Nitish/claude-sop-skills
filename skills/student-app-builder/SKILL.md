---
name: student-app-builder
description: 'End-to-end AI app-building framework (TypeScript, Bun, Tailwind, SQLite) for desktop (NeutralinoJS), mobile (Capacitor), Bun web server, or single-HTML apps via a 5-stage lifecycle: INTENT.md, SPEC.md, PLAN.md, build, review gate. Triggers: build an app, student app builder, intent.md, spec.md, neutralino, capacitor, bun app.'
argument-hint: "[intent|spec|plan|build|review]"
---

# 🎓 Student App Builder — High-Velocity Router

Standardized by **Vivek Sir** (Great Lakes Institute of Management). Eliminates stack bloat using **one language (TypeScript)** + **Bun** + **Tailwind CSS** + **SQLite**.

```
Idea ──▶ 1. INTENT.md ──▶ 2. SPEC.md ──▶ 3. PLAN.md ──▶ 4. Build Phase ──▶ 5. Review Gate ──▶ App
```

---

## ⚡ Core Engineering Rules

1. **Bun First, Shell Second**: Always build & verify core logic/UI in browser first (`bun run dev`, `bun test`). Wrap in **NeutralinoJS** (~20MB desktop) or **Capacitor** (mobile) ONLY after the web core passes, isolating OS APIs behind `src/native/`.
2. **One Phase & One Question at a Time**: Be a patient mentor during Stage 1 (zero tech jargon in `INTENT.md`). Never skip documents or jump ahead during Stage 4.
3. **Ecosystem Integration**:
   - **Version Control & Phase Rollback**: Run [`/version-control init`](../version-control/SKILL.md) at P0 and [`/version-control save "P<n>"`](../version-control/SKILL.md) after every verified phase exit gate so users can switch back to any prior working phase in 1 prompt (`/version-control rollback`).
   - UI & Polish: Pair Stage 4 P6 with [`/designer`](../designer/SKILL.md) & [`/modern-web-guidance`](../modern-web-guidance/SKILL.md).
   - Security & QA: Enforce Stage 5 `app-review-gate` with [`/security fast`](../security/SKILL.md) & [`/testing quick`](../testing/SKILL.md).

---

## 🧭 Step 0: Project State Router (Inspect Folder First)

| Files Found in Project Root | Stage & Module to Load | Action & Output |
| :--- | :--- | :--- |
| **No docs** | **Stage 1: Intent** ([`stages-guide.md`](references/stages-guide.md)) | 9-question interview (1 by 1) → [`templates/INTENT.md`](templates/INTENT.md) |
| **`INTENT.md` only** | **Stage 2: Spec** ([`stages-guide.md`](references/stages-guide.md)) | Numbered `R-n`, screens/states, tools, `T-n` → [`templates/SPEC.md`](templates/SPEC.md) |
| **`INTENT.md` + `SPEC.md`** | **Stage 3: Plan** ([`stages-guide.md`](references/stages-guide.md)) | P0–P7 roadmap with exit gates → [`templates/PLAN.md`](templates/PLAN.md) |
| **All 3 docs (`next`/`in progress`)** | **Stage 4: Build** ([`stages-guide.md`](references/stages-guide.md)) | Tests-first → implement 1 phase → live click-path → update `PLAN.md` |
| **Phase completed** | **Stage 5: Review** ([`stages-guide.md`](references/stages-guide.md)) | Audit `bun test`, `R-n` traceability, secrets & gate verdict |

---

## 📚 Templates & Deep References (`references/` & `templates/`)
- **Detailed Stage 1–5 Checklists & Gate Formats**: [`references/stages-guide.md`](references/stages-guide.md)
- **Standard Project File Tree**: [`references/layout.md`](references/layout.md)
- **Multi-User Server Architecture (`Bun.serve` + Litestream + Caddy)**: [`references/server.md`](references/server.md)
- **Starter Templates**: [`templates/INTENT.md`](templates/INTENT.md) · [`templates/SPEC.md`](templates/SPEC.md) · [`templates/PLAN.md`](templates/PLAN.md)
- **Quick Prompts**: *"Where do we start?"* · *"Let's write INTENT.md"* · *"Build Phase 0 of PLAN.md"* · *"Run app-review-gate"*.
