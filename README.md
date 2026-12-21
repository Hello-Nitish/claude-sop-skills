<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="claude-sop-skills: size it, route it, verify it" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-3fb950?style=flat-square"></a>
  <img alt="9 skills" src="https://img.shields.io/badge/skills-9-58a6ff?style=flat-square">
  <img alt="Claude Code" src="https://img.shields.io/badge/for-Claude%20Code-d29922?style=flat-square">
  <a href="SECURITY.md"><img alt="Audited for secrets and personal data" src="https://img.shields.io/badge/audited-secrets%20%2B%20PII-8b949e?style=flat-square"></a>
</p>

# claude-sop-skills

**`/sop` is a lifecycle orchestrator for Claude Code.** It sizes your task, loads only the skills that size needs, and refuses to call the work done without evidence.

Most skill packs load everything and hope. `/sop` decides first, in one line, then spends tokens in proportion to the job.

## Contents

[How it works](#how-it-works) · [Size tiers](#size-tiers) · [What is in the box](#what-is-in-the-box) · [Install](#install) · [Use it](#use-it) · [Optional companions](#optional-companions) · [Credits and licenses](#credits-and-licenses) · [Security](#security)

## How it works

```mermaid
flowchart LR
    A([Your task]) --> B{Step 0A<br/>Size it}
    B -->|S| C[Fast path<br/>no helper agents]
    B -->|M| D[Archetype chain]
    B -->|L| E[Chain + plan file<br/>+ independent verify]
    B -->|XL| F[Chain + multi-agent DAG]
    C --> G
    D --> G
    E --> G
    F --> G
    G{Done-check<br/>passes with<br/>fresh evidence?}
    G -->|no| H[Escalate on evidence<br/>never retry blindly]
    H --> B
    G -->|yes| I([Ledger line + stop])
```

Every run starts with five always-on rules (Step 0): quarantine large output, keep diffs minimal, ground before mutating, claim nothing without evidence, and save a rollback point before multi-file edits.

## Size tiers

| Size | Profile | Looks like | Loads |
| :-- | :-- | :-- | :-- |
| **S** | `eco` | One file or bug, clear ask, easy to undo | The fast path only. No helper agents |
| **M** | `balanced` | A few files, clear spec | The archetype's full chain |
| **L** | `deep` | Cross-module or unclear spec | M, plus a plan file and independent verification |
| **XL** | `team` | Multi-domain, migration, many files | L, plus the `/multi-agent-basic` DAG and ledger |

Risk raises the tier and never lowers it: secrets, auth, deleting or migrating data, anything public, money. Escalate only on evidence, and stop when the done-check passes.

## What is in the box

| Skill | Role |
| :-- | :-- |
| [`sop`](skills/sop) | The router. Step 0A sizing, 6 archetype fast paths, 19 lazy modules, 20 hook scripts |
| [`karpathy`](skills/karpathy) | Think before coding, simplicity first, surgical changes |
| [`ponytail`](skills/ponytail) | Smallest change that solves the task |
| [`caveman`](skills/caveman) | Terse voice and token-saving toolkit |
| [`anti-hallucinate`](skills/anti-hallucinate) | No completion claim without primary evidence |
| [`version-control`](skills/version-control) | Save points, SemVer and one-prompt rollback |
| [`project-kt`](skills/project-kt) | Session continuity and handoff notes |
| [`multi-agent-basic`](skills/multi-agent-basic) | DAG scheduling with token budget governance |
| [`superpowers`](skills/superpowers) | Brainstorming, root-cause debugging, TDD, verification gate |

<details>
<summary>Modules inside <code>sop</code></summary>

`documentation-and-adrs` · `gravitas` · `gravitas-highstakes` · `humanizer` · `idea-refine` · `internal-comms` · `investigate-first` · `launch-strategy` · `lean-build` · `office-hours` · `omml-latex` · `planning-with-files` · `receiving-code-review` · `saas-growth` · `safe-refactor` · `spec-driven-development` · `surgical-patch` · `verification-gate` · `verify-and-stop`

</details>

## Install

Copy the skill folders into your Claude Code skills directory.

```bash
git clone https://github.com/Hello-Nitish/claude-sop-skills.git
cp -r claude-sop-skills/skills/* ~/.claude/skills/
```

```powershell
git clone https://github.com/Hello-Nitish/claude-sop-skills.git
Copy-Item -Recurse -Force claude-sop-skills\skills\* "$HOME\.claude\skills\"
```

Restart Claude Code. `/sop` and the helper skills are then available.

## Use it

```text
/sop fix the failing date parser test            # sizes to S, one file, done-check = test passes
/sop add CSV export to the reports page          # sizes to M
/sop migrate the auth layer to sessions          # sizes to L or XL, plan file first
```

The final message ends with a one-line ledger, for example `Tier M | loaded: sop, 02, surgical-patch | ~6k tok est`.

## Optional companions

`/sop` links to skills that are **not** in this repo. Those links will not resolve until you install them separately. Everything above works without them.

| Skill | Used for |
| :-- | :-- |
| `context-mode` | Output quarantine. Source-available under the Elastic License 2.0, so it is not redistributed here |
| `security`, `testing` | Security audit and QA lanes |
| `designer`, `design-craft` | UI and UX work |
| `composio`, `mcp-builder` | Third-party app connections |
| `finance`, `legal`, `operations` | Business lanes |

## Credits and licenses

Original work is under the [MIT license](LICENSE). Several modules are adapted from upstream projects, each kept only where its license allows redistribution. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the full list, licenses and what was left out.

## Security

Before publishing, this tree was scanned for secrets, personal data, absolute local paths and risky script patterns. Details are in [SECURITY.md](SECURITY.md). Skills run with your agent's permissions, so read a skill before you install it.
