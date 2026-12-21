## 🔄 The 4-Stage Enterprise Lifecycle (For Complex Multi-Turn Work)

### Stage 1: Triage, Framing & Planning
- **Pre-Flight Grounding**: Read existing architecture, `/docs/PROJECT_STATUS.md` via [`/project-kt pull`](../../project-kt/SKILL.md), and manifests first. Only use `ask_question` when genuine ambiguity cannot be resolved from disk.
- **Cognitive Framing ([`/thinking-skills`](../../thinking-skills/SKILL.md))**: Pick 1 targeted ~3 KB module (`scientific-method`, `kepner-tregoe`, `reversibility`, `triz`, `pre-mortem`, `via-negativa`).
- **Multi-Agent Decomposition ([`/multi-agent-basic`](../../multi-agent-basic/SKILL.md))**: Map parallelizable tiers into a DAG with Task Contracts (`allowedPaths`, test gate), `TOKEN_MANAGER` TRIM rules, Cross-Domain review, and 3-strike circuit breaker.
- **Product Ideation / File Tracking**: `modules/office-hours` (6 forcing questions) · `modules/planning-with-files` (`task_plan.md`, `findings.md`, `progress.md`).

### Stage 2: Intelligence & Security Threat Prep *(On-Demand)*
- **Web & Docs**: [`/agent-reach`](../../agent-reach/SKILL.md) · [`/bypass-crawl4ai`](../../bypass-crawl4ai/SKILL.md) · [`/md-marker`](../../md-marker/SKILL.md) · [`/ocr-marker`](../../ocr-marker/SKILL.md) · [`/multi-docling-model-parser`](../../multi-docling-model-parser/SKILL.md).
- **Binary / App Recon**: [`/reverse-engineer-anything`](../../reverse-engineer-anything/SKILL.md) (REA target router) · [`/replica`](../../replica/SKILL.md) (`01-replica-recon`).
- **Pre-Code Security ([`/security`](../../security/SKILL.md))**: `/security threat-model` (STRIDE/DREAD) + `/security supply-chain` before importing third-party code or skills.

### Stage 3: Craft Execution *(Choose Track)*
- **Track A — Code Craftsmanship**: [`/karpathy`](../../karpathy/SKILL.md) + [`/superpowers`](../../superpowers/SKILL.md) (`brainstorming`, `systematic-debugging`, `test-driven-development`, `receiving-code-review`, `using-git-worktrees`) + Gravitas engines ([`gravitas`](../modules/gravitas/SKILL.md), [`gravitas-highstakes`](../modules/gravitas-highstakes/SKILL.md), [`lean-build`](../modules/lean-build/SKILL.md), [`investigate-first`](../modules/investigate-first/SKILL.md), [`safe-refactor`](../modules/safe-refactor/SKILL.md), [`surgical-patch`](../modules/surgical-patch/SKILL.md), [`code-simplifier`](../modules/code-simplifier/SKILL.md) + `scripts/gravitas_*.py`).
- **Track B — UI, Visuals & Diagrams**: [`/designer`](../../designer/SKILL.md) + [`/modern-web-guidance`](../../modern-web-guidance/SKILL.md) + [`/graphviz`](../../graphviz/SKILL.md) (instant Slate/Dark/Blueprint/Minimal DOT themes).
- **Track C — Content, Decks, Video, Math & GTM**: [`/ppt`](../../ppt/SKILL.md) (Research-First + `.pptx` QA / Frontend Slides) · [`/ai-video-editor`](../../ai-video-editor/SKILL.md) ([`/ffmpeg-skill`](../../ffmpeg-skill/SKILL.md) + [`/hyperframes`](../../hyperframes/SKILL.md)) · [`/linkedin-agent`](../../linkedin-agent/SKILL.md) (11-skill humanized suite) · [`doc-coauthoring`](../modules/doc-coauthoring/SKILL.md) · [`omml-latex`](../modules/omml-latex/SKILL.md) (Word native `<m:oMath>` via `scripts/generate_omml_library.py`) · [`launch-strategy`](../modules/launch-strategy/SKILL.md) (ORB framework) · `saas-growth` ([`cro`](../modules/saas-growth/cro/SKILL.md), [`pricing`](../modules/saas-growth/pricing/SKILL.md), [`marketing-psychology`](../modules/saas-growth/marketing-psychology/SKILL.md)).

### Stage 4: Proof Gate, Security & Handover
1. **QA Verification ([`/testing`](../../testing/SKILL.md))**: Execute `/testing quick`, `/testing property`, `/testing e2e` (Playwright + file-routed snapshots), or `/testing cwv` with `rtk` and observe exit code `0`. Verify [`verification-gate`](../modules/verification-gate/SKILL.md) → [`verify-and-stop`](../modules/verify-and-stop/SKILL.md).
2. **Pre-Flight Security ([`/security fast`](../../security/SKILL.md))**: Zero hardcoded secrets, safe CLI escaping (`cli-security-guardian`), verified auth boundaries (`better-auth`).
3. **Autonomous Execution & Flywheel**: Supports `/goal` (autonomous DoD self-audit loop) and `/learn` (propose rule updates from user corrections).
4. **Continuity & Checkpoint ([`/version-control save`](../../version-control/SKILL.md) + [`/project-kt log`](../../project-kt/SKILL.md))**: Tag verified phase (`ckpt/<phase>`) and update `/docs/PROJECT_STATUS.md` with SHA & next actions for instant resume or 1-prompt rollback.

---
