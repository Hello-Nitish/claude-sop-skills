## 🚀 Step 1: The 6 Archetype Fast-Paths (Classify First)

```mermaid
flowchart TD
    START(["User Request"]) --> CLS{"⚡ Archetype Classifier"}
    CLS -->|"1. Bugfix / Patch"| FP1["⚡ Fast-Path 1: Surgical Fix\n/karpathy + /superpowers debug → /testing quick → Done"]
    CLS -->|"2. Web / Frontend UI"| FP2["🌐 Fast-Path 2: Modern Web UI\n/modern-web-guidance → /designer → /testing cwv & a11y → Done"]
    CLS -->|"3. Full-Stack / Systems"| FP3["💻 Fast-Path 3: Engineering Feature\n/thinking-skills → /multi-agent-basic DAG → /superpowers tdd → /security → /testing"]
    CLS -->|"4. Research / Docs / Content"| FP4["✍️ Fast-Path 4: Synthesis & Growth\nIngest → Doc/SaaS/OMML → /ppt or /linkedin-agent → /anti-hallucinate"]
    CLS -->|"5. Migration / Ops / Backlog"| FP5["🔄 Fast-Path 5: Infra & Backlog Ops\n/migration EMVC | /repo-ops | /maintenance → /security fast"]
    CLS -->|"6. App Builder / Clean Clone"| FP6["🎓 Fast-Path 6: Build or Reconstruct\n/student-app-builder (Bun) | /replica + /reverse-engineer-anything"]
    FP1 & FP2 & FP3 & FP4 & FP5 & FP6 --> GATE["🛡️ Iron Law Gate + /project-kt log"]
```

| Archetype | Typical Tasks | Direct Fast-Path Sequence | Skipped Overhead |
| :--- | :--- | :--- | :--- |
| **⚡ 1. Surgical Fix** | Bugfix, typo, small logic patch, CI failure | Ground → [`/superpowers debug`](../../superpowers/SKILL.md) / `surgical-patch` → [`/testing quick`](../../testing/SKILL.md) (`rtk`) → Verify-and-Stop | Skips PRD, multi-agent, design, threat model |
| **🌐 2. Modern Web UI** | Components, landing pages, dashboards, a11y fixes | [`/modern-web-guidance`](../../modern-web-guidance/SKILL.md) → [`/designer`](../../designer/SKILL.md) (`component`/`landing`/`dashboard`/`audit`) → [`/testing cwv`](../../testing/SKILL.md) | Skips backend threat modeling & OCR |
| **💻 3. Full-Stack / Systems** | Multi-file features, APIs, DB schemas, refactors | [`/thinking-skills`](../../thinking-skills/SKILL.md) → [`/version-control save`](../../version-control/SKILL.md) → [`/multi-agent-basic`](../../multi-agent-basic/SKILL.md) (DAG) → [`/superpowers tdd`](../../superpowers/SKILL.md) → [`/security`](../../security/SKILL.md) → [`/testing`](../../testing/SKILL.md) → Tag Checkpoint | Skips media/PPT/LinkedIn synthesis |
| **✍️ 4. Research & Growth** | Deep research, PRDs, `.docx`+Math, decks, LinkedIn | [`/agent-reach`](../../agent-reach/SKILL.md) / OCR → `doc-coauthoring` / `omml-latex` → [`/ppt`](../../ppt/SKILL.md) or [`/linkedin-agent`](../../linkedin-agent/SKILL.md) → [`/anti-hallucinate`](../../anti-hallucinate/SKILL.md) | Skips code build/shell test gates |
| **🔄 5. Migration & Ops** | DB/API/Agent migrations, GitHub triage, Win11 health | [`/version-control save`](../../version-control/SKILL.md) → [`/migration`](../../migration/SKILL.md) (EMVC) \| [`/repo-ops`](../../repo-ops/SKILL.md) \| [`/maintenance`](../../maintenance/SKILL.md) → [`/security fast`](../../security/SKILL.md) → Rollback/Proof | Skips feature design/PPT |
| **🎓 6. Build or Rebuild** | Student apps (Bun/Neutralino/Capacitor) or app clones | [`/version-control init`](../../version-control/SKILL.md) → [`/student-app-builder`](../../student-app-builder/SKILL.md) \| [`/replica`](../../replica/SKILL.md) + [`/reverse-engineer-anything`](../../reverse-engineer-anything/SKILL.md) | Skips unrelated legacy stacks |

**Business work** is archetype 4 with a domain combo first: [`/finance`](../../finance/SKILL.md) (accounting, close, SOX) · [`/legal`](../../legal/SKILL.md) (contracts, NDA, compliance) · [`/operations`](../../operations/SKILL.md) (process, risk, runbooks, status).

### Size ladder (M = the Direct Fast-Path Sequence above)

| Archetype | S (`eco`) | L / XL (`deep` / `team`) adds |
| :--- | :--- | :--- |
| **1. Surgical Fix** | Ground → `surgical-patch` → `/testing quick` → Verify-and-Stop | `investigate-first`, `gravitas`, an independent `verification-gate`; XL: DAG |
| **2. Modern Web UI** | [`/modern-web-guidance`](../../modern-web-guidance/SKILL.md) → `/designer` (one mode) → visual check | `/testing cwv`, accessibility audit, `/designer audit` |
| **3. Full-Stack / Systems** | Not S: a one-file change is archetype 1 | `planning-with-files`, `gravitas`; XL: `/multi-agent-basic` DAG |
| **4. Research & Growth** | Answer from sources with the evidence rule; open `/agent-reach` only if the web is needed | `planning-with-files`, full `/anti-hallucinate` pass |
| **5. Migration & Ops** | Not S: starts at M (risk) | `gravitas-highstakes`, rehearsed rollback |
| **6. Build or Rebuild** | Not S | `/multi-agent-basic` for parallel slices |

### Done-check (stop when it passes)

| Archetype | Done means |
| :--- | :--- |
| 1. Surgical Fix | The failing case now passes, related tests stay green, the diff touches only needed lines |
| 2. Modern Web UI | Renders at 375 / 768 / 1280, focus is visible by keyboard, no console errors; Core Web Vitals checked if page-level |
| 3. Full-Stack / Systems | New behavior has passing tests, build passes, no secrets, new modules import the way the project's others do, `/security fast` run at M and above |
| 4. Research & Growth | Every figure and quote has a source, the output format matches the ask |
| 5. Migration & Ops | Dry run done, rollback proven, checkpoint tagged |
| 6. Build or Rebuild | App runs and each acceptance item from the spec is checked |

---
