## 10. Provenance & license

This single file was assembled by concatenating the following files from
<https://github.com/Panniantong/Agent-Reach> (commit at clone time):

- `agent_reach/skill/SKILL.md`              (references/routing-zh.md)
- `agent_reach/skill/SKILL_en.md`           (references/routing-en.md)
- `agent_reach/skill/references/{search,social,career,dev,web,video,finance}.md`  (references/*.md)
- `agent_reach/guides/setup-{groq,exa,twitter,xiaohongshu,reddit}.md`             (references/setup-guides.md)
- `docs/{install,troubleshooting,cookie-export}.md`                              (references/top-level-docs.md)
- `pyproject.toml`, `agent_reach/**/*.py`, `agent_reach/scripts/transcribe_xiaoyuzhou.sh`  (resources/)

All YAML frontmatter from the original skill files was stripped and
replaced with a single portable frontmatter at the top of this file. No
content was otherwise modified.

License: MIT (see the upstream repo for the full text). The bundled Python
code drives upstream third-party CLIs (twitter-cli, bili-cli, rdt-cli,
yt-dlp, mcporter, gh, OpenCLI, boss-agent-cli, xiaohongshu-mcp,
mcp-server-linkedin, feedparser, Jina Reader, Exa) that are NOT bundled
and remain under their own licenses.

### Safety & legal scope

This skill is provided strictly for **lawful purposes**: security research,
interoperability analysis permitted under applicable law, personal content
consumption, and educational use. Before invoking any login-backed channel,
the agent should confirm the user has the right to access the target
platform and is using credentials they own. Use dedicated/secondary
accounts for cookie-authenticated platforms to limit ban + exposure risk.

**Do NOT** use this skill to: scrape platforms in violation of their ToS,
bypass anti-bot protections for abuse, access content the user does not
have rights to, or perform write operations (posting, commenting, liking).
