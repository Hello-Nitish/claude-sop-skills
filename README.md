<p align="center">
  <img alt="claude-sop-skills: size it, route it, verify it" src="assets/banner.svg" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-3fb950?style=for-the-badge"></a>
  <img alt="50 skills" src="https://img.shields.io/badge/skills-50-58a6ff?style=for-the-badge">
  <img alt="19 modules" src="https://img.shields.io/badge/sop%20modules-19-bc8cff?style=for-the-badge">
  <img alt="Claude Code" src="https://img.shields.io/badge/for-Claude%20Code-d29922?style=for-the-badge">
  <a href="SECURITY.md"><img alt="Audited for secrets and personal data" src="https://img.shields.io/badge/audited-secrets%20%2B%20PII-8b949e?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="#-see-it-work"><b>See it work</b></a> ·
  <a href="#-how-it-works"><b>How it works</b></a> ·
  <a href="#-size-tiers"><b>Size tiers</b></a> ·
  <a href="#-the-six-archetypes"><b>Archetypes</b></a> ·
  <a href="#-whats-in-the-box"><b>The skills</b></a> ·
  <a href="#-install"><b>Install</b></a> ·
  <a href="#-faq"><b>FAQ</b></a>
</p>

> [!NOTE]
> **In one sentence:** `/sop` reads your request, decides how big the job is (S, M, L or XL), loads only the skills that size needs, and will not say "done" until it has fresh proof.

---

## 🤔 Why this exists

Most skill packs follow one rule: load everything, hope for the best. That burns context on a one-line fix and under-prepares a migration. `/sop` flips it around. It decides first, in one line, then spends effort in proportion to the job.

| | A typical skill pack | `/sop` |
| :-- | :-- | :-- |
| **Loading** | Everything up front | Lazy: a router file, then only the modules the task needs |
| **A one-line bugfix** | Runs the same heavy workflow as a rewrite | Size S: no helper agents, one fast path |
| **A risky migration** | Same workflow as a typo | Risk raises the tier, so it gets a plan file, a rollback point and independent proof |
| **"It works"** | Taken on trust | Needs a fresh exit code `0` or other primary evidence |
| **After a failure** | Retries the same thing | Escalates on evidence and never retries an identical fix |
| **Cost visibility** | Invisible | Ends with a one-line ledger: tier, what loaded, estimated tokens |

---

## ▶ See it work

<p align="center">
  <img alt="Animated terminal: /sop fixes a failing test by sizing it S, routing to the surgical fix path, patching two lines, proving the result and printing a ledger" src="assets/terminal.svg" width="100%">
</p>

That run is an S-tier bugfix. Here is what each line did and why it matters.

| Line | What happened | Why it matters |
| :-- | :-- | :-- |
| `size` | The request was classed S (profile `eco`): one file, easy to undo | Nothing heavier than needed gets loaded |
| `route` | Matched archetype 1, Surgical Fix | Picks a ready-made path instead of inventing a plan |
| `ground` | Read the code and the failing test before editing | Stops the model guessing about code it has not seen |
| `patch` | `surgical-patch` changed only the lines the bug lives in | Small diffs are easy to review and easy to undo |
| `proof` | Ran the tests and checked the exit code | "Should work" is banned. Proof is required |
| `done` | Printed the ledger line | You can see what the run cost and what it loaded |

> [!TIP]
> The session above is illustrative. The numbers in the ledger are estimates, not measurements. Run `/context` in Claude Code to see real token use.

---

## ⚙ How it works

<p align="center">
  <img alt="Animated flow: your task, size it, route it, build it, prove it, with a red loop back to sizing when proof fails" src="assets/flow.svg" width="100%">
</p>

Five stages, in order:

1. **Your task.** You type `/sop` and say what you want in plain language. No special syntax.
2. **Size it (Step 0A).** One line decides S, M, L or XL and the matching budget profile. The size is set once. Only the escalation rules can raise it, and nothing can lower it.
3. **Route it.** The request is matched to one of six archetypes (bugfix, UI, feature, research, migration, build). Each archetype is a short, pre-written chain of skills.
4. **Build it.** Before multi-file edits `/sop` takes a save point so you can roll back in one prompt. Then it runs the chain and loads only what the tier allows.
5. **Prove it.** The archetype's done-check runs. If it passes, `/sop` prints the ledger and stops, with no extra scope. If it fails, the red loop fires: escalate on evidence, never retry the same fix unchanged.

### The five always-on rules (Step 0)

These apply to every run, at every size, before any file is touched.

| # | Rule | In plain words | Skill behind it |
| :-- | :-- | :-- | :-- |
| 1 | **Quarantine big output** | Test logs, builds and browser snapshots go to files, not into the conversation | `context-mode` (companion) or `rtk` |
| 2 | **Minimum diff, terse voice** | Change only what the ask needs, match the existing style, add no extras | [`karpathy`](skills/karpathy), [`ponytail`](skills/ponytail), [`caveman`](skills/caveman) |
| 3 | **Ground before mutating** | Read the real code, manifests and `--help` before planning or editing | built into `sop` |
| 4 | **Evidence before claims** | No completion claim without a fresh exit code `0` or primary evidence. Phrases like "should work" and "looks good" are banned | [`anti-hallucinate`](skills/anti-hallucinate) |
| 5 | **Save point and rollback** | Checkpoint before multi-file edits, restore in one prompt if anything breaks | [`version-control`](skills/version-control) |

---

## 📏 Size tiers

<p align="center">
  <img alt="Animated cards for S, M, L and XL showing what each size looks like, what it loads and when it escalates" src="assets/tiers.svg" width="100%">
</p>

| Size | Profile | Typical request | What it loads | Escalate when |
| :-- | :-- | :-- | :-- | :-- |
| **S** | `eco` | One file or one bug, clear ask, easy to undo | The fast path and nothing else. No helper agents | One failed verification |
| **M** | `balanced` | A few files, clear spec | The archetype's full chain | Two failed verifications |
| **L** | `deep` | Cross-module work or an unclear spec | M, plus the lifecycle reference, a plan file and independent verification | Two failed verifications |
| **XL** | `team` | Multi-domain work, migrations, many files | L, plus the multi-agent DAG and a token ledger | Two failed verifications |

**Risk raises the tier, never lowers it.** Touching secrets, auth or permissions, deleting or migrating data, anything public or irreversible, or anything involving money bumps the size up.

**Stop when the done-check passes.** Finishing early is a feature. `/sop` adds no scope after the check is green.

<details>
<summary><b>Worked example: an S-tier bugfix</b></summary>

> `/sop fix the failing date parser test`

- **Size:** S. One file, easy to undo, clear ask.
- **Route:** archetype 1, Surgical Fix.
- **Loads:** `sop` plus the archetype 1 fast path and `surgical-patch`. No helper agents.
- **Does:** reads `parser.py` and the failing test, patches the narrowest layer, reruns the tests.
- **Done means:** the failing case now passes, related tests stay green, and the diff touches only the needed lines.
- **If it fails once:** escalate, because S allows one failed verification.

</details>

<details>
<summary><b>Worked example: an M-tier feature</b></summary>

> `/sop add CSV export to the reports page`

- **Size:** M. A few files, clear spec.
- **Route:** archetype 3, Full-Stack / Systems.
- **Chain:** frame the problem, take a save point, run a small task DAG, write tests first (TDD), run `/security fast`, run the tests, tag a checkpoint.
- **Done means:** new behavior has passing tests, the build passes, no secrets are exposed, and new modules import the way the project's other modules do.
- **Not S:** a feature across several files is never size S.

</details>

<details>
<summary><b>Worked example: an XL migration</b></summary>

> `/sop migrate the auth layer from tokens to sessions`

- **Size:** XL. Auth is a risk trigger, and it spans many files.
- **Route:** archetype 5, Migration and Ops, which never starts below M.
- **Adds:** `planning-with-files` (`task_plan.md`, `findings.md`, `progress.md`), the `gravitas-highstakes` module, a multi-agent DAG with a token ledger, and a rehearsed rollback.
- **Done means:** dry run done, rollback proven, checkpoint tagged.

</details>

---

## 🧭 The six archetypes

Every request is classified into one of six paths. Each path is a short chain, so the model does not improvise a workflow from scratch.

```mermaid
flowchart TD
    START(["Your request"]) --> CLS{"Classify"}
    CLS -->|"bug, typo, CI failure"| A1["1 Surgical Fix"]
    CLS -->|"components, pages, a11y"| A2["2 Modern Web UI"]
    CLS -->|"multi-file features, APIs, schemas"| A3["3 Full-Stack / Systems"]
    CLS -->|"research, docs, decks, posts"| A4["4 Research & Growth"]
    CLS -->|"migrations, triage, upkeep"| A5["5 Migration & Ops"]
    CLS -->|"new app or clean-room clone"| A6["6 Build or Rebuild"]
    A1 & A2 & A3 & A4 & A5 & A6 --> GATE["Proof gate + continuity log"]
```

| Archetype | You say something like | The chain (middle steps are skipped at size S) | It is done when | What it skips |
| :-- | :-- | :-- | :-- | :-- |
| **1. Surgical Fix** | "fix this failing test" | Ground → debug or `surgical-patch` → quick tests → verify and stop | The failing case passes, related tests stay green, the diff is minimal | PRDs, multi-agent, design, threat models |
| **2. Modern Web UI** | "build a pricing page" | Platform primitives check → design → performance and a11y check | Renders at 375, 768 and 1280px, focus is visible by keyboard, no console errors | Backend threat modeling |
| **3. Full-Stack / Systems** | "add CSV export" | Think → save point → DAG → TDD → security → tests → checkpoint | New behavior has passing tests, the build passes, no secrets, imports match the project | Media, deck and social synthesis |
| **4. Research & Growth** | "research X and write a brief" | Ingest sources → draft → format → evidence pass | Every figure and quote has a source, and the format matches the ask | Code build and shell test gates |
| **5. Migration & Ops** | "migrate the schema" | Save point → migrate, triage or maintain → security fast → rollback proof | Dry run done, rollback proven, checkpoint tagged | Feature design and decks |
| **6. Build or Rebuild** | "build me a desktop app" | Init version control → app builder or clean-room clone | The app runs and each acceptance item in the spec is checked | Unrelated legacy stacks |

> [!NOTE]
> Archetypes 3, 5 and 6 are never size S. A one-file change is archetype 1, and migrations start at M because of their risk.

---

## 🏗 The four-stage lifecycle for large work

Size L and XL work walks four stages in order. Small tasks skip this and go straight to a fast path.

<p align="center">
  <img alt="Animated four-column lifecycle: triage and plan, intel and threat prep, craft, proof and handover" src="assets/lifecycle.svg" width="100%">
</p>

1. **Triage and plan.** Read the project's status file first, pick *one* thinking model (not all 28), break the work into a DAG with task contracts, and keep `task_plan.md`, `findings.md` and `progress.md` on disk.
2. **Intel and threat prep.** On demand only. Research, recon, and a supply-chain check before importing any third-party code or skill.
3. **Craft.** Pick one track: code, UI and diagrams, or content. Restraint, test-first and minimal diffs apply throughout.
4. **Proof and handover.** Tests exit `0`, the verification gate passes, a secret scan runs, a checkpoint is tagged and the status file is updated, so the next session can resume instantly or roll back in one prompt.

---

## 📦 What's in the box

Fifty skills in five groups: the **core** that `/sop` always leans on, the **engineering lane** for testing, security, migrations and more, the **design lane** for UI work (archetype 2), the **media and business lane** for decks, video, posts, finance and legal (archetype 4), and an **extras** group of 14 more skills for web, browser, search and research tasks. Open any row for what it does and when it matters.

### Core

<details open>
<summary><b><code>sop</code></b>: the router and orchestrator</summary>

<br>

The entry point. A short `SKILL.md` does the sizing and routing, then lazily opens only the reference or module it needs.

- **Step 0A** sizes the task and sets the budget profile.
- **Six archetype fast paths** (see above) and the **four-stage lifecycle** for large work.
- **19 modules** under [`skills/sop/modules`](skills/sop/modules), listed below.
- **20 scripts** under [`skills/sop/scripts`](skills/sop/scripts) that back the `gravitas` modules (see below).

</details>

<details>
<summary><b><code>karpathy</code></b>: four rules against common LLM coding mistakes</summary>

<br>

Think before coding, simplicity first, surgical changes, goal-driven execution. Bias toward caution over speed. For a trivial one-line fix, it just does it.

</details>

<details>
<summary><b><code>ponytail</code></b>: the smallest change that fully solves the task</summary>

<br>

A "lazy senior developer" mode. It pushes for the minimal diff and a reply a busy human can read in one pass. It pairs with `karpathy`: one sets the restraint, the other enforces it.

</details>

<details>
<summary><b><code>caveman</code></b>: terse voice and a token-saving toolkit</summary>

<br>

Switch on with `/caveman` (or `/ultracave`, `/megacave` for more compression) and it stays on until you say "stop caveman". It also ships helpers such as commit-message, review, compress and stats modules.

</details>

<details>
<summary><b><code>anti-hallucinate</code></b>: no claim without evidence</summary>

<br>

Guardrails for factual claims: named papers and authors, exact statistics, quotes, dates, library versions and niche entities. If the model cannot ground a claim, it should say so instead of inventing one.

</details>

<details>
<summary><b><code>version-control</code></b>: save points and one-prompt rollback</summary>

<br>

Phase and task checkpoints, atomic commits, secret and test checks before saving, semantic versions, and an instant rollback. Modes: `init`, `save`, `rollback`, `status`, `worktree`, `release`, `bisect`. It auto-runs `git init` on an untracked project.

</details>

<details>
<summary><b><code>project-kt</code></b>: knowledge transfer between sessions</summary>

<br>

`log` records progress, status, architecture and next steps in `/docs`. `pull` reads those notes and resumes work. Use it when a long job spans several sessions or hands over between agents.

</details>

<details>
<summary><b><code>multi-agent-basic</code></b>: parallel work without context blow-up</summary>

<br>

DAG task scheduling plus a live token budget. Roles are tiered (Architect, Specialist, Reviewer, Verifier), context is insulated between agents, bulky intermediate output goes to files, and a 3-strike circuit breaker stops runaway retries. Used at size XL.

</details>

<details>
<summary><b><code>superpowers</code></b>: software craftsmanship discipline</summary>

<br>

Brainstorming before building, four-phase root-cause debugging, red-green TDD, rigorous handling of code review feedback, git worktrees, and the verification-before-completion gate that blocks "done" without evidence.

</details>

### Engineering lane

These are the skills that archetypes 1, 3, 5 and 6 route to.

<details>
<summary><b><code>security</code></b>: threat modeling, app-sec guardrails and a skill antivirus</summary>

<br>

Tiered checks: `fast` (secrets and shell-injection grep in seconds), `audit`, `supply-chain`, `auth`. Modules: **threat-modeling** (STRIDE and DREAD), **appsec-guardrails** (OWASP-style review), **agent-skill-antivirus** (a 10-engine scanner for other skills' scripts, manifests and configs, with `malware-trojan-antivirus` as an alias) and **cli-security-guardian** (command injection and shell-escaping review).

Its scanner can download a skill from a URL or GitHub when you ask it to scan one. It only fetches what you point it at.

</details>

<details>
<summary><b><code>testing</code></b>: unit to end-to-end, plus performance and compatibility</summary>

<br>

Functional, non-functional, change-related (smoke, sanity, regression) and test-strategy modules, plus `web-performance`, `execution-visibility` and `gh-fix-ci` for failing CI runs. Modes include `quick`, `e2e`, `cwv` and `ci`.

</details>

<details>
<summary><b><code>migration</code></b>: reversible schema, data and API migrations</summary>

<br>

Plans a migration with a dry run and a proven rollback before anything real changes. Modules cover agent settings and workflows moving between tools. Archetype 5 always starts here at size M or above.

</details>

<details>
<summary><b><code>maintenance</code></b>: Windows 11 health and servicing</summary>

<br>

Read-only inventory first (hardware, drivers, startup, stability), then repairs such as DISM and SFC, and safe disk cleanup. It is Windows only.

</details>

<details>
<summary><b><code>repo-ops</code></b>: GitHub PRs, issues and recaps</summary>

<br>

Four modules: `pr-review` (batch review by size), `pr-triage` (triage with draft review comments), `issue-triage` (backlog and duplicate detection) and `repo-recap`.

</details>

<details>
<summary><b><code>thinking-skills</code></b>: 28 structured-reasoning models, loaded one at a time</summary>

<br>

Decision, diagnosis, systems, risk and strategy frames such as pre-mortem, via-negativa and reversibility. Each module is small, and `/sop` loads exactly one. Invoke it by hand. It never applies a frame you did not ask for.

</details>

<details>
<summary><b><code>plannotator</code></b>: annotate plans, diffs and files for review</summary>

<br>

Plan review, code review and annotation of files, URLs and folders. Useful when you want to mark up a plan before the agent runs it.

</details>

<details>
<summary><b><code>mcp-builder</code></b>: build good MCP servers</summary>

<br>

A guide to designing and implementing Model Context Protocol servers that let an LLM use an external service well.

</details>

<details>
<summary><b><code>student-app-builder</code></b>, <b><code>replica</code></b> and <b><code>reverse-engineer-anything</code></b>: archetype 6</summary>

<br>

- **student-app-builder**: a five-stage framework for TypeScript, Bun, Tailwind and SQLite apps, from `INTENT.md` through `SPEC.md` and `PLAN.md` to a desktop, mobile, server or single-file app.
- **replica**: a clean-room clone pipeline, from reconnaissance and schema planning through design tokens, screens, backend, tests and parity scoring.
- **reverse-engineer-anything**: explains or reconstructs software from the shipped artifact, with a lookup matrix for native, managed, Electron and firmware targets.

Use these only on software you have the right to analyze.

</details>

### Design lane

Archetype 2 (Modern Web UI) routes here. Rule one of the lane: check what the platform already gives you before writing custom code.

<details>
<summary><b><code>designer</code></b>: the UI and UX director</summary>

<br>

A router with a few hard floor rules for every UI task: query platform primitives first (`<dialog>`, popovers, container queries, view transitions), ban template-looking output, declare design tokens once, and meet accessibility and performance gates. It picks one bold idea and one named style per job.

Bundled modules: **design-impeccable** (design, critique, audit and polish), **hallmark** (an anti-slop linter and theme tools), **ui-ux-pro-max** (searchable styles, palettes and font pairings), **ux-toolkit** (UX research, personas, journey maps and heuristic reviews), **interrupt-ui**, **lottie-animator**, and the small utility modules **frontend-design**, **theme-factory**, **brand-guidelines**, **algorithmic-art**, **slack-gif-creator** and **web-artifacts-builder**.

</details>

<details>
<summary><b><code>design-craft</code></b>: a loop for raising visual quality</summary>

<br>

Brief, find a reference, draft, critique, fix, verify. Works for web pages, slides, documents and video frames, with a checklist per output type.

</details>

<details>
<summary><b><code>modern-web-guidance</code></b>: look up modern web best practice first</summary>

<br>

A searchable set of current HTML, CSS and client-side JS guidance: dialogs, popovers, tables, dark mode, container queries, view transitions, forms, accessibility and Core Web Vitals. It is meant to run before you hand-write the same thing.

</details>

<details>
<summary><b><code>graphviz</code></b>: architecture and flow diagrams as DOT</summary>

<br>

Design, generate, style and render workflows, state machines, ERDs, decision trees, network topologies and call graphs with four ready-made themes.

</details>

<details>
<summary><b><code>kibo-ui</code></b>, <b><code>watermelon-ui</code></b> and <b><code>bencho</code></b>: ready-made React components</summary>

<br>

Component sources your agent can pull into a shadcn/ui project. **kibo-ui** adds composable pieces such as a dropzone, color picker, kanban and calendar. **watermelon-ui** is a free, source-backed component and block catalog. **bencho** has 43 interactive blocks (toast stack, signature pad, rolling counter and more) plus UI sounds.

</details>

<details>
<summary><b><code>better-interface-pack</code></b> and <b><code>make-interfaces-feel-better</code></b>: polish</summary>

<br>

Design-engineering details: shadows, borders, radius, typography, hover and press states, enter and exit animation, optical alignment, and the interface-copy and accessibility passes that turn a working screen into a good one.

</details>

### Media and business lane

Archetype 4 (Research and Growth) routes here. These skills call outside APIs only with keys you provide.

<details>
<summary><b><code>ppt</code></b>: research-first decks and native PowerPoint</summary>

<br>

Starts from research and a narrative, then builds an editable `.pptx` with a render, lint and fix quality loop, or an animated HTML deck. Modules: **ppt-builder** (built on ppt-master), **frontend-slides**, **infographic** and **pptx**. Brand template packs, the 12,000-icon library and the sound libraries are not included, because of their licenses and size.

</details>

<details>
<summary><b><code>ai-video-editor</code></b>, <b><code>ffmpeg-skill</code></b> and <b><code>hyperframes</code></b>: video and audio</summary>

<br>

- **ffmpeg-skill**: local FFmpeg tools for cut, join, reframe, speed, captions, overlays, silence removal, loudness and platform exports.
- **hyperframes**: write a video as HTML and render it to MP4. Launch films, explainers, charts, captions and title cards.
- **ai-video-editor**: the router that picks between them, plus **manim-skill** (math animation), **motion-canvas**, **thumbnail-first-frame** (click-through and first-frame checks) and **canva-edit** (drive the Canva desktop app).

The bundled stock sound effects are not included. Hyperframes works without them.

</details>

<details>
<summary><b><code>linkedin-agent</code></b>: a writing and engagement pack that never posts</summary>

<br>

Eleven modules covering post hooks, comments, replies, profile scoring, a weekly plan, a long-form repurposer, carousels, DMs, inbox triage and an audit. It writes drafts only. You post them.

</details>

<details>
<summary><b><code>finance</code></b> and <b><code>legal</code></b>: accounting and contracts</summary>

<br>

- **finance**: journal entries and accruals, month-end close, reconciliation, financial statements, variance analysis and SOX 404 testing.
- **legal**: contract review against a negotiation playbook, NDA triage, vendor checks, compliance checks, risk assessment, meeting briefs and signature routing.

These are working aids, not professional advice. Have a qualified person review anything that matters.

</details>

### Extras

Fourteen more skills. Each one keeps its own license file or has a note on origin.

| Skill | What it does | License |
| :-- | :-- | :-- |
| `agent-reach` | Reads and searches the web across platforms | MIT |
| `bypass-crawl4ai` | Scrapes pages, including JavaScript-heavy ones, with crawl4ai | Apache-2.0 |
| `chrome-extensions` | Builds Manifest V3 Chrome extensions | Apache-2.0 |
| `seo` | Site and page SEO audits, Core Web Vitals and GEO | MIT |
| `impeccable` | Design, critique, audit and polish for frontend work | Apache-2.0 |
| `qa-testing-autonomous-playwright` | Playwright browser tests: scripts, screenshots, responsive and link checks | MIT |
| `art_connect` | Connects to ArtCraft creative apps through their CLI (the apps keep their own licenses) | MIT |
| `design-patterns`, `performance`, `ship`, `rtk` | Rust design patterns, CLI performance, PR shipping and a token-saving command wrapper | Apache-2.0 |
| `threejs-parallax` | 2.5D layered parallax with Three.js | MIT |
| `multi-docling-model-parser` | Converts documents into structured sidecars for downstream use | Original work (root MIT) |
| `canva-edit` | Drives the Canva desktop app with computer-use tools | Original work (root MIT) |

### Modules inside `sop`

<details>
<summary><b>All 19 modules, one line each</b></summary>

<br>

| Module | What it is for |
| :-- | :-- |
| `surgical-patch` | Fix bugs at the narrowest responsible layer, with regression proof |
| `investigate-first` | Diagnose unclear failures with ranked hypotheses before editing |
| `lean-build` | Build features with strict scope, repo reuse and an explicit stop condition |
| `safe-refactor` | Restructure code while preserving behavior, with checks before and after |
| `verification-gate` | Block any "done" claim until verification commands have run |
| `verify-and-stop` | Prove existing work meets acceptance, without expanding scope |
| `receiving-code-review` | Handle review feedback with technical rigor, not blind agreement |
| `gravitas` | Evidence-driven engineering engine with policy, repo and verification scripts |
| `gravitas-highstakes` | Stricter variant for risky, irreversible changes |
| `planning-with-files` | Persistent `task_plan.md`, `findings.md` and `progress.md` for multi-step work |
| `office-hours` | Stress-test product assumptions with six forcing questions before coding |
| `idea-refine` | Turn a vague idea into a sharper one with divergent then convergent thinking |
| `spec-driven-development` | A gated spec, plan and tasks workflow |
| `documentation-and-adrs` | Record decisions as architecture decision records |
| `internal-comms` | Status updates, newsletters and FAQs |
| `humanizer` | Strip the telltale signs of AI-written prose |
| `omml-latex` | Native Word equations from LaTeX |
| `launch-strategy` | Product launch planning (ORB framework) |
| `saas-growth` | Conversion, pricing and marketing psychology for SaaS |

</details>

<details>
<summary><b>The <code>scripts/</code> folder (optional, advanced)</b></summary>

<br>

These back the `gravitas` modules: a pre-tool and post-tool hook, a completion gate (`stop_gate.py`), hash-linked append-only evidence records (`evidence_chain.py`), session init, resume and status helpers, and runners that execute a bug reproducer or validator and record the result as evidence.

They do nothing on their own. They only run if you register them as Claude Code hooks, and the skills work without them. Read each script before you wire it in.

</details>

---

## 🚀 Install

**1. Get the files**

```bash
git clone https://github.com/Hello-Nitish/claude-sop-skills.git
```

**2. Copy the skills into Claude Code's skills folder**

```bash
cp -r claude-sop-skills/skills/* ~/.claude/skills/
```

```powershell
Copy-Item -Recurse -Force claude-sop-skills\skills\* "$HOME\.claude\skills\"
```

**3. Restart Claude Code**, then check that it worked by typing `/sop` and a small request.

<details>
<summary><b>Want just one skill?</b></summary>

<br>

Copy a single folder, for example `skills/karpathy`, into `~/.claude/skills/`. The helper skills work on their own. Only `sop` links across to the others, and those links simply go nowhere if a skill is missing.

</details>

<details>
<summary><b>Updating later</b></summary>

<br>

`git pull` in your clone, then copy the folders over again. If you edited a skill locally, compare before overwriting.

</details>

---

## 🧩 Use it

```text
/sop fix the failing date parser test            # sizes S: one file, proof = tests pass
/sop add CSV export to the reports page          # sizes M: tests first, security check
/sop migrate the auth layer to sessions          # sizes XL: plan file, DAG, rehearsed rollback
```

Be specific about what "done" means and `/sop` will check against that. Every run ends with a ledger line such as `Tier M | loaded: sop, 02, surgical-patch | ~6k tok est`.

---

## ❓ FAQ

<details>
<summary><b>Does this make Claude slower or more expensive?</b></summary>

<br>

The opposite is the goal. Sizing happens in one line, and small tasks load almost nothing. The costly paths (plan files, multi-agent DAGs) only switch on at sizes L and XL, where the extra care pays for itself.

</details>

<details>
<summary><b>Do I need the companion skills?</b></summary>

<br>

No. The core works alone. Some routing rows point at companions such as `security`, `testing` and `designer`. When one is missing, those links do not resolve, and `/sop` carries on with what you have. Install a companion to unlock its lane.

</details>

<details>
<summary><b>How do I influence the size it picks?</b></summary>

<br>

The tier is set once from the scope you state, so describe the scope clearly: which files, how many, whether the spec is settled. Risk can still raise a tier, and nothing lowers one once it is set.

</details>

<details>
<summary><b>Is it safe to install?</b></summary>

<br>

Skills run with your agent's permissions, so read before you install. This tree was scanned for secrets, personal data, local paths and risky script patterns before publishing. See [SECURITY.md](SECURITY.md).

</details>

<details>
<summary><b>Why are some upstream skills missing?</b></summary>

<br>

Only modules whose license allows redistribution are included. Everything left out is listed, with the reason, in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

</details>

---

## 🔌 Optional companions

`/sop` links to skills that are **not** in this repo. Those links will not resolve until you install them separately. Everything above works without them.

| Skill | Used for |
| :-- | :-- |
| `context-mode` | Output quarantine. Source-available under the Elastic License 2.0, so it is not redistributed here |
| `animate-ui` | Animated React components. License forbids redistributing the components, so install it from its own repo |
| Parts of `designer` | The `design-taste-frontend`, `logo-design` and `canvas-design` modules (image, font and logo libraries), plus modules whose license could not be confirmed. See the notices file |
| `composio` | Third-party app connections |
| `remotion-best-practices` | React video. Upstream has no license file, so it is not included |
| `operations` | Process, risk and runbook skill. Its source had no license file, so it is not included |
| `animate-ui`, `context-mode`, `mirofish`, `md-marker`, `ocr-marker`, `composio`, `unstill`, `remotion-best-practices`, `operations` | Excluded for license or data reasons, or not verified. See the notices file |
| `clawsec`, `better-auth`, `semgrep-rules` | Parts of the original security skill not redistributed here for license reasons. See the notices file |

## ⚖️ Legal

- **Disclaimer:** see [DISCLAIMER.md](DISCLAIMER.md). Skills are provided as is. Finance and legal skills are not advice. Output may be wrong, and agents act on what you install.
- **Licenses:** the original work is MIT ([LICENSE](LICENSE)). Third-party material keeps its own license. See the notices file.
- **Trademarks:** names of products, companies and creators describe compatibility or source only. They do not imply endorsement.

## 📜 Credits and licenses

Original work is under the [MIT license](LICENSE). Several modules are adapted from upstream projects, each kept only where its license allows redistribution. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the full list, licenses and what was left out.

## 🔒 Security

Before publishing, this tree was scanned for secrets, personal data, absolute local paths and risky script patterns. Details are in [SECURITY.md](SECURITY.md).
