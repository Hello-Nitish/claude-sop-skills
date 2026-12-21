---
name: agent-reach
description: "MUST USE to research, search, look up, or read anything on the internet, or when the user shares a URL or platform (Twitter/X, Reddit, Facebook, Instagram, YouTube, GitHub, Bilibili, XiaoHongShu, Xiaoyuzhou, LinkedIn, Boss直聘, V2EX, Xueqiu, RSS). Chinese: 调研, 搜索, 全网调研. NOT for: writing reports, posting, liking, or platforms with a dedicated skill."
trigger: research|search|look up|find|调研|搜索|查一下|搜搜|全网调研|Twitter|X 推特|Reddit|Facebook|Instagram|YouTube|GitHub|B站 bilibili|小红书 xiaohongshu xhs|小宇宙 podcast|LinkedIn|Boss直聘 招聘|V2EX|雪球 xueqiu|RSS feed|Jina reader|Exa search|yt-dlp|mcporter|agent-reach
version: 1.5.0
author: Combined from https://github.com/Panniantong/Agent-Reach
license: MIT
metadata:
  homepage: https://github.com/Panniantong/Agent-Reach
---

# Agent Reach (Portable Edition)

Capability layer that selects, installs, health-checks, and routes upstream internet-access tools (twitter-cli, bili-cli, rdt-cli, yt-dlp, mcporter, gh, OpenCLI, …). It is not a scraper: after installation the agent calls those tools directly. Bundled Python source: [resources/](resources/). Upstream CLIs stay under their own licenses.

Load only the file the task needs:

| Need | Read |
|---|---|
| Bootstrap, compatibility, install steps | [references/bootstrap.md](references/bootstrap.md) |
| Routing table and zero-config commands | [references/routing-table.md](references/routing-table.md) |
| Routing rules, Chinese (primary) | [references/routing-zh.md](references/routing-zh.md) |
| Routing rules, English | [references/routing-en.md](references/routing-en.md) |
| Invoke / do-not-invoke lists | [references/invoke.md](references/invoke.md) |
| Category docs | [search](references/search.md), [social](references/social.md), [career](references/career.md), [dev](references/dev.md), [web](references/web.md), [video](references/video.md), [finance](references/finance.md) |
| Setup guides (Groq, Exa, Twitter, XiaoHongShu, Reddit) | [references/setup-guides.md](references/setup-guides.md) |
| Install, troubleshooting, cookie export | [references/top-level-docs.md](references/top-level-docs.md) |
| Quick reference and platform map | [references/quick-reference.md](references/quick-reference.md) |
| Source file index | [references/bundle-tree.md](references/bundle-tree.md) |
| Provenance and license | [references/provenance.md](references/provenance.md) |

## Standing rules (apply for the whole session)

1. **Health-check before acting**: for multi-backend or login-backed platforms (XiaoHongShu / Reddit / Bilibili / Twitter / Facebook / Instagram / Boss直聘), run `agent-reach doctor --json` first. Use a populated `active_backend`; `active_backend: null` means Doctor deliberately skipped a live probe to avoid browser-cookie reads or remote writes, not that no backend exists.
2. **Announce what you use**: say "using agent-reach, platform X via backend Y" before starting.
3. **On failure, follow the retry chains in the category docs.** Never guess commands.
4. **For broad research tasks**: combine platforms (Exa for web search, Twitter/Reddit for discussions, XiaoHongShu/Bilibili for Chinese perspectives), collect in parallel, then synthesize.
5. **Watch versions for the user**: after a substantial multi-platform task, run `agent-reach check-update` (one API call). If a new version exists, append one line to your wrap-up: "Agent Reach vX.Y.Z is available — paste this to me to update: 帮我更新 Agent Reach： https://raw.githubusercontent.com/Panniantong/agent-reach/main/docs/update.md". Never interrupt the current task to update; never nag about the same version twice.

## Workspace rules

**Never create files in the agent workspace.** Use `/tmp/` for temporary output and `~/.agent-reach/` for persistent data (tokens, cookies, config).

## Invoke / do not invoke

- **Invoke:** research, deep-dive, search, or "what do people say about X" requests; any named platform; any web URL.
- **Do not invoke:** writing reports, analyses, or translations (this skill only fetches); write operations on social platforms (posting, commenting, liking, following); platforms that already have a dedicated installed skill; APK installs.
