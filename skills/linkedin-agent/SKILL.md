---
name: linkedin-agent
description: 'LinkedIn ghostwriting and engagement pack; writes only, never posts. Hook formulas, comment types, thread triage, profile scorer, weekly plan, long-form repurposer, PDF carousel builder, DMs, inbox triage, post audit, humanizer. Triggers: LinkedIn post, humanize this, score my profile, carousel, DM this person.'
argument-hint: "[post|comment|reply|profile|plan|human|carousel|repurpose|dm|inbox|audit]"
---

# 💼 LinkedIn Agent — Modular 11-Skill Pack

Modularized from `Jakeschincariol/linkedin-agent-skill`. **Load ONLY the active skill module (`modules/*.md`)** — `voice.md`, `hooks.json`, `rubric.json`, `slop.json`, and local zero-dependency Python scripts (`humanize.py`, `detect.py`) are pre-extracted in `bundled/`, cutting initial token load by **~94.5%** (94 KB → ~5 KB).

## 🛡️ Non-Negotiables (Enforced Across Every Step)
- **Write only — NEVER auto-post**: Always output a copy-ready block. User posts manually. No LinkedIn browser automation or scraping.
- **Zero fabrication**: Missing user metrics return `{{your number}}` with a clear flag.
- **Mandatory Humanizer Gate**: Run every drafted post/comment/DM through [`bundled/li-human/humanize.py`](bundled/li-human/humanize.py) and [`bundled/li-human/detect.py`](bundled/li-human/detect.py) directly using `python` (Windows) / `python3` (POSIX) before presenting to the user.
- **Load Voice Profile First**: Read `bundled/templates/voice.md` (or `~/.claude/linkedin/voice.md` if customized) before drafting.

## ⚡ Fast-Path Skill Router

| Step | Sub-Command / Module | Purpose & Output | Bundled Assets (`bundled/`) |
| :-: | :--- | :--- | :--- |
| **1** | [`modules/01-li-post.md`](modules/01-li-post.md) | 3 hooks from 21 formulas + full humanized draft | `li-post/hooks.json` |
| **2** | [`modules/02-li-comment.md`](modules/02-li-comment.md) | 9 tactical comment archetypes (never generic fluff) | — |
| **3** | [`modules/03-li-reply.md`](modules/03-li-reply.md) | Thread triage (lead / substance / peer / support / noise) | — |
| **4** | [`modules/04-li-profile.md`](modules/04-li-profile.md) | Score profile /100 on 12-part rubric & rewrite fix-first | `li-profile/rubric.json` |
| **5** | [`modules/05-li-plan.md`](modules/05-li-plan.md) | Weekly posting calendar & 10 target engagement accounts | — |
| **6** | [`modules/06-li-human.md`](modules/06-li-human.md) | Strip em-dashes, AI slop & watermarks + 5-check score | `li-human/humanize.py`, `detect.py`, `slop.json` |
| **7** | [`modules/07-li-carousel.md`](modules/07-li-carousel.md) | Slide-by-slide 1080×1350 PDF document post builder | — |
| **8** | [`modules/08-li-repurpose.md`](modules/08-li-repurpose.md) | Turn 1 video/newsletter into 5 standalone weekly posts | — |
| **9** | [`modules/09-li-dm.md`](modules/09-li-dm.md) | 200-char invite note + opener + max 2 follow-ups | — |
| **10** | [`modules/10-li-inbox.md`](modules/10-li-inbox.md) | Triage DMs (lead/recruiter/peer/ask/spam) & flag templates | — |
| **11** | [`modules/11-li-audit.md`](modules/11-li-audit.md) | Rank published posts by engagement rate & reach multiple | — |
