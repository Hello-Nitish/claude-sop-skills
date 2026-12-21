## 8. Quick reference & platform map

### Supported platforms (16)

| Platform | Zero-config | Configures to unlock | How to configure |
|---|---|---|---|
| 🌐 Web (Jina Reader) | ✅ read any page | — | none |
| 📺 YouTube | ✅ subtitles + search | — | none |
| 📡 RSS | ✅ parse any feed | — | none |
| 🔍 Exa search | — | ✅ semantic search | auto-config (MCP, no key) |
| 📦 GitHub | ✅ read public repos + search | private repos, PRs, forks | `gh auth login` |
| 🐦 Twitter/X | ✅ read single tweet (Jina) | search, timeline, articles | "帮我配 Twitter" |
| 📺 Bilibili | ✅ search + details (bili-cli) | subtitles (OpenCLI) | "帮我配 B站" |
| 📖 Reddit | — (no zero-config path) | search + read posts | desktop OpenCLI or rdt-cli + Cookie |
| 📘 Facebook | — | search, profile, feed, groups | desktop OpenCLI |
| 📷 Instagram | — | user search, profile, posts, explore | desktop OpenCLI |
| 📕 XiaoHongShu | — | search, read, comments | OpenCLI (existing session) or Cookie-Editor |
| 💼 LinkedIn | ✅ Jina read public pages | profile/company/jobs | `uvx mcp-server-linkedin@latest --login` |
| 🎯 Boss直聘 | CDP health check | search + JD (dedicated Chrome) | "帮我配 Boss直聘" — dedicated Chrome on 127.0.0.1:9222 |
| 💻 V2EX | ✅ hot/node/topic/user (public API) | — | none |
| 📈 Xueqiu | — | quotes, search, hot stocks | `agent-reach configure --from-browser chrome --platform xueqiu` |
| 🎙️ Xiaoyuzhou podcast | — | audio → text (Groq Whisper) | `agent-reach configure groq-key` |

### Channel-to-backend map (current selection)

```
channels/
├── web.py          → Jina Reader
├── twitter.py      → twitter-cli ▸ OpenCLI ▸ bird
├── youtube.py      → yt-dlp
├── github.py       → gh CLI
├── bilibili.py     → bili-cli ▸ OpenCLI ▸ search API (yt-dlp retired for B站)
├── reddit.py       → OpenCLI ▸ rdt-cli (no zero-config path, login required)
├── facebook.py     → OpenCLI (desktop browser session)
├── instagram.py    → OpenCLI (desktop browser session)
├── xiaohongshu.py  → OpenCLI ▸ xiaohongshu-mcp ▸ xhs-cli
├── linkedin.py     → mcp-server-linkedin ▸ Jina Reader
├── boss.py         → boss-agent-cli (strict CDP, dedicated Chrome profile)
├── xiaoyuzhou.py   → transcribe.sh (Groq Whisper large-v3)
├── v2ex.py         → public V2EX API (curl)
├── xueqiu.py       → Xueqiu API (login cookie required)
├── rss.py          → feedparser (Python)
├── exa_search.py   → Exa via mcporter
└── __init__.py     → channel registry (doctor detection)
```

### Authentication boundaries (critical)

- **Twitter**: cookies saved by `agent-reach configure twitter-cookies` are
  used ONLY by `doctor` to verify explicit credentials are present. Doctor
  does NOT run `twitter status`, does NOT configure the current shell.
  Before any direct `twitter` call, the agent MUST set `TWITTER_AUTH_TOKEN`
  and `TWITTER_CT0` in the child-process environment. Never log or echo
  their values.
- **XiaoHongShu**: Agent Reach must NOT log the user in or read browser
  cookies. OpenCLI may use only an existing Chrome session explicitly
  controlled by the user. If none exists, do NOT automate login; use a
  manual Cookie-Editor export with xiaohongshu-mcp or a legacy tool instead.
- **Boss直聘**: do NOT trust `boss status` for CDP browser login state —
  it only validates the local `~/.boss-agent/auth/session.enc` store. Use
  the browser `wt2` cookie probe in `agent-reach doctor` plus the user's
  visual confirmation. Never judge login state from the page URL:
  `security-check` / `zhipin-security` / `_security_check` pages are
  anti-bot challenges that appear even when logged in. `AUTH_EXPIRED` from
  a search is the ground truth for a logged-out browser — go straight to
  the login flow + `login --cdp`.
- **Cookie safety**: use a dedicated/secondary account, not the user's
  primary account. Cookie auth carries ban risk + credential exposure risk.

### Safety defaults

| Mode | Command | Behaviour |
|---|---|---|
| Read-only check (default) | `agent-reach install --env=auto` | checks machine, lists missing deps, no system changes |
| Explicit system install | `agent-reach install --env=auto --system` | installs external tools + writes config (only after user approval) |
| Preview only | `agent-reach install --env=auto --dry-run` | shows what `--system` would do |
| Compatibility alias | `agent-reach install --env=auto --safe` | same as default |

### Directory rules (never violate)

| Purpose | Directory | Example |
|---|---|---|
| Config & tokens | `~/.agent-reach/` | `~/.agent-reach/config.yaml` (mode 0600) |
| Upstream tool repos | `~/.agent-reach/tools/` | `~/.agent-reach/tools/xiaoyuzhou/` |
| Temporary files | `/tmp/` | `/tmp/yt-dlp-output/` |
| Working copy of package | `${SKILL_ROOT}/` (agent-chosen) | `~/.agent-reach-src/` |

**Never create files in the agent workspace.** It pollutes the user's
project directory and can break their agent over time.

---
