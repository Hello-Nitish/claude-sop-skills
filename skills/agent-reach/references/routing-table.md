## 4. Routing table & zero-config commands

| User intent | Category | Reference file |
|---------|------|---------|
| Web / code search | search | [search.md](search.md) |
| XiaoHongShu / Twitter / Bilibili / V2EX / Reddit / Facebook / Instagram | social | [social.md](social.md) |
| Jobs / LinkedIn / Boss直聘 | career | [career.md](career.md) |
| GitHub / code | dev | [dev.md](dev.md) |
| Web pages / articles / RSS | web | [web.md](web.md) |
| YouTube / Bilibili / podcast transcripts | video | [video.md](video.md) |
| Xueqiu / stock quotes | finance | [finance.md](finance.md) |

### Zero-config quick commands (no login needed)

```bash
# Exa web search (MCP, no API key)
mcporter call exa.web_search_exa query="query" numResults=5

# Read any web page via Jina Reader
curl -s "https://r.jina.ai/URL"

# GitHub search
gh search repos "query" --sort stars --limit 10

# YouTube subtitles (never use yt-dlp for Bilibili; retry chain in video.md)
yt-dlp --write-sub --write-auto-sub --skip-download -o "/tmp/%(id)s" "URL"

# V2EX hot topics (public API, no auth)
curl -s "https://www.v2ex.com/api/topics/hot.json" -H "User-Agent: agent-reach/1.0"

# Bilibili search (bili-cli, no login)
bili search "query" --type video -n 5
```

### Login-backed platforms (pick by doctor's `active_backend`)

```bash
# Twitter search (twitter-cli preferred; retry chain in social.md)
#   TWITTER_AUTH_TOKEN and TWITTER_CT0 must be set in the child-process env
export TWITTER_AUTH_TOKEN="..."
export TWITTER_CT0="..."
twitter search "query" -n 10

# Reddit (no zero-config path — OpenCLI or rdt-cli, login required)
opencli reddit search "query" -f yaml   # desktop
rdt search "query" --limit 10            # legacy/server

# XiaoHongShu (desktop prefers OpenCLI; uses user's existing Chrome session)
opencli xiaohongshu search "query" -f yaml

# Facebook / Instagram (desktop OpenCLI, reuses browser login)
opencli facebook search "query" -f yaml
opencli facebook groups -f yaml
opencli instagram search "query" -f yaml       # user search
opencli instagram user USERNAME -f yaml        # recent posts from one user

# Boss直聘 (desktop, dedicated loopback-only Chrome on port 9222)
boss --browser-source existing-browser --cdp-url http://localhost:9222 search "大模型" --city 广州 --page 1
```

### Environment check (always run first for login-backed platforms)

```bash
agent-reach doctor --json     # channel availability + active_backend per platform
```

### Discovering OpenCLI adapters

When the routing table lacks a needed platform or command, run `opencli list`,
then inspect `opencli <platform> --help`. Discovery proves only that an adapter
exists, not that authentication or target content works. Run read-only commands
only when the user's task requires that platform, and require non-empty content.

---

## 5. Reference appendix (per-category detail docs)

The category reference documents are separate files in this folder: search.md, social.md, career.md, dev.md, web.md, video.md, finance.md. Load only the one the routing table points to. (Reference docs are written in Chinese; the commands themselves are universal.)
