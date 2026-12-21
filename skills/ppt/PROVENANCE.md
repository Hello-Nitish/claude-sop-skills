# Provenance: ppt

- Upstream: composite: hugohe3/ppt-master, op7418/NanoBanana-PPT-Skills, zarazhangrui/frontend-slides, amigoscode/infographics-skill, anthropics/skills
- Compared against (2026-12-04): amigoscode/infographics-skill @ 90b4791 2026-06-24; anthropics/skills @ 6e83444 2026-12-01; hugohe3/ppt-master @ bb99adb 2026-12-03; op7418/NanoBanana-PPT-Skills @ 0c18b9a 2026-01-19; zarazhangrui/frontend-slides @ 9906a34 2026-06-23
- License: not recorded in tree (check upstream)
- Modules traced to upstream: 7 (7 identical or near-identical, rest reconciled or locally adapted)
- Local changes: compact router + lazy `references/` (Pass 1); 3-way upstream updates, encoding repair, link repairs, oversized modules split into `references/` (Pass 2). Gates and instructions moved verbatim, never removed.
- Update rule: diff upstream against this tree per file (local==base -> take upstream; both changed -> 3-way merge); never overwrite wholesale.
- Link repairs (2026-12-06): added upstream `docs/zh/animations.md` and `docs/zh/audio-narration.md` from hugohe3/ppt-master @ 5f2ce77 (the only two zh files that were linked); rewrote their links to this install's layout. Placeholder examples (`xxx.md`, `CONTRIBUTING.md` upstream-only) left as-is.
