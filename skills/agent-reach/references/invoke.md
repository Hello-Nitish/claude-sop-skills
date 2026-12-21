## 3. When to invoke / NOT invoke this skill

### Invoke when the user's request matches any of:

- "research this topic" / "do a deep dive on X" / "search the web for X"
- "see what people say about X" / "look this up"
- Chinese: 调研 / research / 搜索 / search / 查 / 找 / look up; 全网调研 X /
  帮我调研一下 X / 查一下 X / 搜搜 X / 看看大家怎么评价 X
- The user mentions any platform: Twitter/X, Reddit, Facebook, Instagram,
  YouTube, GitHub, Bilibili, XiaoHongShu, Xiaoyuzhou podcast, LinkedIn,
  Boss直聘, V2EX, Xueqiu, RSS, or any web URL.

### Do NOT invoke when:

- The user wants to **write** content (reports, analyses, translations,
  summaries). Agent Reach only FETCHES internet content; it does not
  synthesise.
- The user wants **write operations** on social platforms: posting,
  commenting, liking, following. Agent Reach is read-only.
- The platform already has a dedicated skill installed in the host system
  (prefer that skill — Agent Reach defers).
- The user only wants to install or run an APK (different toolchain).

---
