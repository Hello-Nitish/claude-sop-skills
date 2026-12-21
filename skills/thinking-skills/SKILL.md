---
name: thinking-skills
description: >
  Modular Catalog of 28 structured-reasoning models (tjboudreaux/cc-thinking-skills) for
  decisions, diagnosis, systems, risk, strategy, and innovation. High-velocity lazy-loading
  router (~3KB per module vs 111KB monolith). Manual invocation only — never auto-apply unrequested frames.
argument-hint: "[model-name|question]"
---

# 🧠 Structured Thinking Skills — Lazy Modular Router

Loads **ONLY the single ~3 KB module** matching the active reasoning task (slashing token burn by **~94%** vs monolithic loading).

---

## ⚡ 5-Second Direct Problem → Model Lookup

Need a single fast frame without running the full router? Pick from the immediate triggers below and `read_file` ONLY that file:

| Immediate Symptom / Situation | Pick Model & Read ONLY This File |
| :--- | :--- |
| Bug has multiple plausible causes | [`modules/diagnose/thinking-scientific-method.md`](modules/diagnose/thinking-scientific-method.md) |
| Symptoms known, need systemic root cause | [`modules/diagnose/thinking-five-whys-plus.md`](modules/diagnose/thinking-five-whys-plus.md) |
| Bug happens in A, not B (IS/IS-NOT) | [`modules/diagnose/thinking-kepner-tregoe.md`](modules/diagnose/thinking-kepner-tregoe.md) |
| Local fix breaks remote subsystem | [`modules/diagnose/thinking-systems.md`](modules/diagnose/thinking-systems.md) |
| Docs/assumptions conflict with live code | [`modules/diagnose/thinking-map-territory.md`](modules/diagnose/thinking-map-territory.md) |
| Reversible vs irreversible architectural fork | [`modules/decide/thinking-reversibility.md`](modules/decide/thinking-reversibility.md) |
| Need strongest counter-argument first | [`modules/decide/thinking-steel-manning.md`](modules/decide/thinking-steel-manning.md) |
| Two design goals seem mutually exclusive | [`modules/create/thinking-triz.md`](modules/create/thinking-triz.md) |
| Complexity creeping up; strip bloat first | [`modules/create/thinking-via-negativa.md`](modules/create/thinking-via-negativa.md) |
| Before major launch/deploy ("assume failure") | [`modules/execution-risk/thinking-pre-mortem.md`](modules/execution-risk/thinking-pre-mortem.md) |
| System bottleneck / pipeline throughput slow | [`modules/execution-risk/thinking-theory-of-constraints.md`](modules/execution-risk/thinking-theory-of-constraints.md) |

---

## 🧭 Execution Rules

1. **Direct Invocation**: When the user names a model (e.g., *"pre-mortem"*), read ONLY that file via `read_file`.
2. **Ambiguous Selection**: Read [`modules/composition/thinking-model-router.md`](modules/composition/thinking-model-router.md) (returns `NONE`, `1` primary, or up to `3` via [`thinking-model-combination.md`](modules/composition/thinking-model-combination.md)).
3. **Never Auto-Invoke Unsolicited**: Only apply when requested or routed via `/sop` / `/multi-agent-basic`.

## Map

| Section | Load |
|---|---|
| 📚 Complete 28-Model Catalog (`modules/`) | [references/03-complete-28-model-catalog-modules.md](references/03-complete-28-model-catalog-modules.md) |
