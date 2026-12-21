# 🎓 Student App Builder — Detailed Stage Checklists (Stages 1–5)

Load this reference guide ONLY when actively authoring `INTENT.md`, `SPEC.md`, `PLAN.md`, or executing the `app-build-phase` / `app-review-gate`.

---

## Stage 1: Intent & Ideation (`INTENT.md`)
**Goal:** One-page plain-language summary (zero tech jargon). Use [`../templates/INTENT.md`](../templates/INTENT.md).

**Ask these 9 questions ONE BY ONE:**
1. **The User:** Who specifically is this for? (Concrete role, never "everyone").
2. **The Problem:** What pain do they face today and how do they cope?
3. **The Magic Moment:** End-to-end single-sitting flow and core delight/result.
4. **Where AI Acts:** Autonomous vs human-approved decisions + error fallback.
5. **Data & Privacy:** Files/accounts touched and local vs server storage.
6. **Platform:** Desktop (NeutralinoJS), Mobile (Capacitor), Multi-user Server (`Bun.serve`), or Single HTML? Offline or online?
7. **Limits:** Timeframe, API cost cap, deadlines, student skill level.
8. **Out of Scope:** Minimum 3 explicit Version-1 non-goals.
9. **Success Metric:** One measurable demo test.

---

## Stage 2: Testable Specification (`SPEC.md`)
**Goal:** Every requirement numbered (`R-n`) and traceable to `INTENT.md`. Use [`../templates/SPEC.md`](../templates/SPEC.md).

**Required Sections:**
1. **Summary** (3-sentence pitch) & **Scenarios** (`S-1`, `S-2`: *As a... I want... So that...*).
2. **Requirements (`R-n`)** & **Acceptance Tests (`T-n`)** in `Given / When / Then` format.
3. **Screens & States**: Define `Empty`, `Loading`, `Error`, and `Success` states for every screen.
4. **Data Model**: Entities, fields, storage (SQLite WASM / localStorage), lifetime.
5. **Agent Loop & Tools**: Max step caps, zod tool schemas, risk level, human confirmation on destructive tools, failure fallbacks.
6. **Providers & Keys**: User-supplied at runtime / env vars; **NEVER** hardcoded in git or client bundles.
7. **Stack Defaults**: TS, Bun, HTML, Tailwind 3.x, SQLite (optional rationale-gated: `sqlite-vec`, `vis-network`, `zod`).
8. **Non-Functional & Risks**: Local-first, keyboard/a11y basics, zero secret logging, prompt-injection/cost mitigations.

---

## Stage 3: Phased Roadmap (`PLAN.md`)
Use [`../templates/PLAN.md`](../templates/PLAN.md). Each phase includes Goal, Tasks, **Exit Gate (clickable flow + test)**, `R-n`/`T-n` IDs, Risks, and Starter Prompt.

### Desktop / Mobile / HTML Track:
- **P0:** Bun Web Skeleton (`bun init`, TS, Tailwind, HTML, `bun run dev/build`, `bun test`).
- **P1:** Native Shell (NeutralinoJS/Capacitor) wrapping P0 + `src/native/` adapter *(skip for HTML-only)*.
- **P2:** Vertical Slice with deterministic mock/scripted AI.
- **P3:** Real Model Integration (runtime settings screen + clean invalid-key error UI).
- **P4:** Agent Loop & Tools (step limits + confirmation modals).
- **P5:** Persistence (SQLite schema + restart survival; optional P5b `sqlite-vec`/`vis-network`).
- **P6:** Polish & Safety (empty/error boundaries, guardrail check).
- **P7:** Package & Release (binary/APK/single HTML, demo script, README).

### Multi-User Server Track:
See [`server.md`](server.md) (`P0` `Bun.serve` + `/health` + Docker → `P1` SQLite + zod API → `P2` cookie auth → `P3` SSE slice → `P4` rate/spend caps → `P5` sandboxed queue → `P6` privacy audit → `P7` Caddy HTTPS + Litestream).

---

## Stage 4: Build Engine (`app-build-phase`)
Build **ONE phase at a time**:
1. Restate current `next` phase gate, `R-n`/`T-n`, and exit click-path.
2. Write failing `bun test` checks FIRST → verify they fail.
3. Implement cleanly in small modular commits (`rtk bun test`).
4. Run live app (`bun run dev`), execute gate click-path, capture proof.
5. Update `PLAN.md` (`done`), `CHANGELOG.md`, `DECISIONS.md` → stop & provide next starter prompt.

---

## Stage 5: Independent Review Gate (`app-review-gate`)
Verify codebase directly (never trust builder claims):
1. Run `bun install`, `bun test`, build script (exit code `0`).
2. Check every `R-n`/`T-n`: rate **MET**, **PARTLY**, or **MISSING** with `file:line`.
3. Run secret & safety scan (`/security fast`) + verify destructive tools require user confirmation + check for scope drift.
4. Emit report in exact Gate Report format:

```markdown
### 📋 Phase Review: P<n> - <Title>
- **Verdict:** [PASS | PASS WITH NOTES | FAIL]
- **Automated Evidence:** `bun test` passing (X tests, 0 failures)
- **Requirements Coverage:**
  - R-1: MET (src/agent/loop.ts:45)
  - R-2: MET (src/storage/db.ts:12)
- **Gate Click-Path:** Verified working in local browser/shell.
- **Security & Secrets:** CLEAN (zero exposed keys, confirmation enforced).
- **Action Items / Next Phase:** Ready to proceed to P<n+1>.
```
