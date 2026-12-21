## 9. Bundled Python source (shipped under resources/)

On first invocation, write each block below to the indicated path under
a copy at `${SKILL_ROOT}/` (made from `resources/`). Install from that copy:

```bash
cd ${SKILL_ROOT}
pip install -e .           # or: pipx install --force ${SKILL_ROOT}
```

The `agent-reach` CLI entry point is `agent_reach.cli:main`. After install,
the agent can run `agent-reach install`, `agent-reach doctor`,
`agent-reach configure <subcommand>`, `agent-reach transcribe`,
`agent-reach check-update`, etc. directly.

File tree shipped under `resources/` (relative to this skill folder):

```
${SKILL_ROOT}/
├── pyproject.toml
├── agent_reach/
│   ├── __init__.py
│   ├── cli.py
│   ├── core.py
│   ├── config.py
│   ├── doctor.py
│   ├── probe.py
│   ├── cookie_extract.py
│   ├── transcribe.py
│   ├── utils/
│   │   ├── __init__.py            (empty file — just `touch` it)
│   │   ├── paths.py
│   │   ├── text.py
│   │   ├── url.py
│   │   └── process.py
│   ├── integrations/
│   │   ├── __init__.py            (empty file — just `touch` it)
│   │   └── mcp_server.py
│   ├── backends/
│   │   ├── __init__.py            (empty file — just `touch` it)
│   │   └── opencli.py
│   ├── channels/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── bilibili.py
│   │   ├── boss.py
│   │   ├── exa_search.py
│   │   ├── facebook.py
│   │   ├── github.py
│   │   ├── instagram.py
│   │   ├── linkedin.py
│   │   ├── mcporter.py
│   │   ├── reddit.py
│   │   ├── rss.py
│   │   ├── twitter.py
│   │   ├── v2ex.py
│   │   ├── web.py
│   │   ├── xiaohongshu.py
│   │   ├── xiaoyuzhou.py
│   │   ├── xueqiu.py
│   │   ├── youtube.py
│   │   └── _opencli_site.py
│   ├── scripts/
│   │   └── transcribe_xiaoyuzhou.sh
│   ├── skill/
│   │   ├── SKILL.md               (== routing-zh.md)
│   │   ├── SKILL_en.md            (== routing-en.md)
│   │   └── references/            (== the category .md files)
│   └── guides/                    (== setup-guides.md)
```

For the `agent_reach/utils/__init__.py`, `agent_reach/integrations/__init__.py`,
`agent_reach/backends/__init__.py` package markers, just create empty files
(or write a single docstring line). The full implementations ship as files in resources/
below.

