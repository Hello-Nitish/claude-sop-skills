## Overview (restored verbatim from the original SKILL.md intro)

A single self-contained skill file that bundles the entire `Agent-Reach`
package (skill docs, references, setup guides, install/troubleshooting
guides, the full Python source tree, and the xiaoyuzhou transcription script)
so it can be loaded into **any** agentic system — Claude Code, Cursor, Cline,
Aider, OpenDevin, AutoGPT, LangGraph, OpenClaw, custom LLM harnesses, etc.

> Source: <https://github.com/Panniantong/Agent-Reach>
> License: MIT. The bundled Python code drives upstream third-party CLIs
> (twitter-cli, bili-cli, rdt-cli, yt-dlp, mcporter, gh, OpenCLI, etc.) that
> are NOT bundled and remain under their own licenses.

**What Agent Reach is:** a capability layer that selects, installs, health-
checks, and routes between upstream internet-access tools. It is NOT another
scraper — after installation, the agent calls upstream tools (twitter, bili,
rdt, yt-dlp, mcporter, gh, opencli, …) directly. Agent Reach is the selector,
installer, doctor, and router.

## 0. How to use this skill in any agentic system

This file is a **portable skill contract**. The host agent is expected to:

1. **Copy the bundled Python package** from `resources/` (next to SKILL.md) into a
   working directory the agent controls, preserving relative paths. Then
   `pip install -e .` (or `pipx install .`) that copy to expose the `agent-reach`
   CLI. Never run pip inside the skill folder; it would write build artifacts there.

2. **Resolve `${SKILL_ROOT}`** to that working copy. All routing paths are
   written as `${SKILL_ROOT}/...`.

3. **Follow the routing rules** in [routing-table.md](routing-table.md), plus
   [routing-zh.md](routing-zh.md) (Chinese) or [routing-en.md](routing-en.md) (English),
   when the user asks to research, search, or read from any of the 16 supported
   platforms. The skill activates on the trigger phrases in the frontmatter.

4. **Always run `agent-reach doctor --json` first** for any login-backed platform
   (XiaoHongShu / Reddit / Bilibili / Twitter / Facebook / Instagram / Boss直聘).
   The `active_backend` field tells you which backend serves that platform; pick
   commands from the matching reference file.

5. **Read the category references** ([search](search.md), [social](social.md),
   [career](career.md), [dev](dev.md), [web](web.md), [video](video.md),
   [finance](finance.md)) and [setup-guides.md](setup-guides.md) when the workflow
   points to them. Each is a plain file in this folder; no external fetch is needed.

### Compatibility matrix

| Host system | How it loads this file |
|---|---|
| Claude Code (plugin) | Load as a skill; `${SKILL_ROOT}` = working copy of `resources/`. |
| Cursor / Cline / Continue | Keep the skill folder intact; agent copies `resources/` to a workspace dir on first use. |
| OpenClaw | Set `tools.profile = "coding"` first so the agent can exec shell commands; otherwise the skill cannot run install/doctor. |
| Aider / OpenDevin / AutoGPT | Agent copies `resources/` to a workspace dir and runs `pip install -e .` there. |
| Custom LLM harness | Inject as system/tool-use prompt; agent copies `resources/` file by file with its file-write tool. |

### One-time bootstrap (agent-side)

```text
1. Pick a working dir, e.g. ~/.agent-reach-src/  (this becomes ${SKILL_ROOT}).
2. Copy the contents of resources/ into ${SKILL_ROOT}/ (preserve relative paths).
3. cd ${SKILL_ROOT} && pip install -e .     # or: pipx install --force ${SKILL_ROOT}
4. agent-reach install --env=auto            # read-only check (default; safe)
5. agent-reach doctor                        # show channel status
6. Only after explicit user approval: agent-reach install --env=auto --system --channels=<list>
```
