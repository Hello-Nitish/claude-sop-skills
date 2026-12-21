# Provenance: sop

- Upstream: composite: OthmanAdi/planning-with-files, coreyhaines31/marketingskills, handpeng/word-formula-omml, obra/superpowers + custom lanes
- Compared against (2026-12-04): JuliusBrussee/caveman @ 41d4d9a 2026-11-29; OthmanAdi/planning-with-files @ fce3bd2 2026-12-04; anthropics/skills @ 6e83444 2026-12-01; coreyhaines31/marketingskills @ 68882ca 2026-12-01; obra/superpowers @ 22f0b46 2026-11-03; rtk-ai/rtk @ c089965 2026-12-01
- License: not recorded in tree (check upstream)
- Modules traced to upstream: 11 (11 identical or near-identical, rest reconciled or locally adapted)
- Local changes: compact router + lazy `references/` (Pass 1); 3-way upstream updates, encoding repair, link repairs, oversized modules split into `references/` (Pass 2). Gates and instructions moved verbatim, never removed.
- Update rule: diff upstream against this tree per file (local==base -> take upstream; both changed -> 3-way merge); never overwrite wholesale.
- Added 2026-12-04 (cloned from upstream HEAD): design-doc-mermaid (spillwavesolutions/design-doc-mermaid), internal-comms (anthropics/skills), idea-refine / spec-driven-development / documentation-and-adrs (addyosmani/agent-skills), humanizer (blader/humanizer).
- Added 2026-12-05: threejs-parallax (JudyZZ/threejs-parallax, MIT, commit 2e9e083).
- Added 2026-12-06: routing rows for kibo-ui, watermelon-ui, bencho, animate-ui, unstill, make-interfaces-feel-better (sources as listed in designer/PROVENANCE.md).
- 2026-12-16: added Step 0A (size S/M/L/XL, budget profile, risk bump, evidence-based escalation, one-line ledger) to the router; size ladder and done-check tables appended to references/02; Step 0 item 2 gained a one-line gloss; description and a stale '22 suites' title updated. No existing instruction removed (5 lines edited on purpose).- 2026-12-16 (round 2): Step 0 item 3 adds a project-import-style rule; Step 0A adds 'set the tier once'; archetype 3 done-check adds import check.