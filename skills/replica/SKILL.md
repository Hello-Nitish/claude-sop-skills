---
name: replica
description: 'Clean-room app cloning pipeline: recon map, stack and schema planning, design tokens, screen builds, backend, auth, payments, E2E tests, parity scoring, rebrand, launch assets, deploy. Triggers: clone this app, reverse engineer X, build my own version of X, replica.'
argument-hint: "[recon|architect|design|build|backend|test|diff|entrepreneur|brand|launch|deploy] [app]"
---

# 🧬 Replica — Clean-Room App Cloning Pipeline (Modular Router)

Modularized from the 11-skill pipeline (`Jakeschincariol/replica-skill`). **Load ONLY the active step module (`modules/*.md`)** — pre-extracted Python tools and templates live ready-to-run in `bundled/`, cutting initial token load by **~96%** (130 KB → ~5 KB). Invoke scripts directly from `<skill_dir>/bundled/...` using `python` on Windows or `python3` on POSIX (standard-library only, zero `pip` installs, offline).

## 🛡️ Non-Negotiables (Enforced Across Every Step)
- **Clean-room only**: Rebuild UX patterns & functionality; NEVER copy original code, assets, trademarks, or copy.
- **Public sources & user account only**: Reading, not scraping; user creates accounts, buys domains, and provides keys.
- **No fabricated proof**: Every claim, review quote, or parity score links to observed output. Rebrand sweep must pass before deploy.

## ⚡ 11-Stage Pipeline Router

```
recon → architect → design → build → backend → test → diff → entrepreneur → brand → launch → deploy
```

| Step | Module File | Deliverable / Purpose | Pre-Extracted Tools (`bundled/`) |
| :-: | :--- | :--- | :--- |
| **1** | [`modules/01-replica-recon.md`](modules/01-replica-recon.md) | Recon map: screens, flows, components, inferred schema, feature matrix | `replica-recon/recon-map.md`, `features.csv` |
| **2** | [`modules/02-replica-architect.md`](modules/02-replica-architect.md) | Stack, DB schema, API routes, thin vertical slice build order | `replica-architect/architecture.md` |
| **3** | [`modules/03-replica-design.md`](modules/03-replica-design.md) | Design tokens, primitives, WCAG contrast audit | `replica-design/tokens.json`, `contrast.py` |
| **4** | [`modules/04-replica-build.md`](modules/04-replica-build.md) | Screen-by-screen implementation with all states (empty/loading/error) | — |
| **5** | [`modules/05-replica-backend.md`](modules/05-replica-backend.md) | Auth, migrations, access rules, Stripe/payments, jobs, security check | — |
| **6** | [`modules/06-replica-test.md`](modules/06-replica-test.md) | E2E Playwright specs, click-through QA, severity bug reports | `replica-test/test-plan.md`, `bug-report.md`, `e2e.example.spec.ts` |
| **7** | [`modules/07-replica-diff.md`](modules/07-replica-diff.md) | Feature parity score & layout pixel diff (colour-agnostic) | `replica-diff/imgdiff.py`, `parity.py` |
| **8** | [`modules/08-replica-entrepreneur.md`](modules/08-replica-entrepreneur.md) | Mine public reviews into ranked complaints, fix plan & positioning | `replica-entrepreneur/reviews.py`, `themes.json` |
| **9** | [`modules/09-replica-brand.md`](modules/09-replica-brand.md) | Naming, domain/trademark checks, palette, logo brief & leftover sweep | `replica-brand/sweep.py` |
| **10** | [`modules/10-replica-launch.md`](modules/10-replica-launch.md) | Landing page, pricing positioning, Store listing lint & launch plan | `replica-launch/listing.py`, `listing.example.json` |
| **11** | [`modules/11-replica-deploy.md`](modules/11-replica-deploy.md) | Preflight gate, DNS/SSL, production Stripe live check & observability | `replica-deploy/preflight.md` |

## 🤝 Recommended Ecosystem Cross-Links
- Checkpoint every completed stage (`build`, `backend`, `brand`, `deploy`) with [`/version-control save`](../version-control/SKILL.md) for instant 1-prompt rollback if parity or deploy preflight fails.
- Combine Step 3/4 UI with [`/designer`](../designer/SKILL.md) & [`/modern-web-guidance`](../modern-web-guidance/SKILL.md).
- Combine Step 5/11 security & QA with [`/security fast`](../security/SKILL.md) and [`/testing e2e`](../testing/SKILL.md).
