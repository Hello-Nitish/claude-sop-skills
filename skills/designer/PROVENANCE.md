# Provenance: designer

- Upstream: composite: pbakaus/impeccable, vercel-labs/agent-skills, emilkowalski/skills, Nutlope/hallmark, nextlevelbuilder/ui-ux-pro-max-skill, anthropics/skills, GoogleChrome/modern-web-guidance
- Compared against (2026-12-04): ComposioHQ/awesome-claude-skills @ be2a406 2026-07-24; Nutlope/hallmark @ 04977e1 2026-11-11; anthropics/skills @ 6e83444 2026-12-01; emilkowalski/skills @ f2a50de 2026-12-02; nextlevelbuilder/ui-ux-pro-max-skill @ 0cc7527 2026-12-04; pbakaus/impeccable @ 63469aa 2026-12-03; vercel-labs/agent-skills @ 5a37a63 2026-11-20
- License: not recorded in tree (check upstream)
- Modules traced to upstream: 27 (26 identical or near-identical, rest reconciled or locally adapted)
- Local changes: compact router + lazy `references/` (Pass 1); 3-way upstream updates, encoding repair, link repairs, oversized modules split into `references/` (Pass 2). Gates and instructions moved verbatim, never removed.
- Update rule: diff upstream against this tree per file (local==base -> take upstream; both changed -> 3-way merge); never overwrite wholesale.
- Added 2026-12-04 (all MIT unless noted, cloned from upstream HEAD): logo-design (kaankiziltug/logo-design-skill), design-taste-frontend (leonxlnx/taste-skill), ux-toolkit (Owl-Listener/designer-skills, 111 skills), better-interface-pack (jakubkrehel/skills), knobs (vinenastudio/knobs, packages/devknobs/skills/knobs), algorithmic-art / canvas-design / slack-gif-creator / web-artifacts-builder (anthropics/skills, see their own licenses), fix-layout-shift (emilkowalski/skills), react-view-transitions / composition-patterns (vercel-labs/agent-skills).
- Added 2026-12-05: threejs-parallax (JudyZZ/threejs-parallax, MIT, commit 2e9e083).
- Added 2026-12-06: kibo-ui (shadcnblocks/kibo, MIT, components from packages/*, commit 3d63cdb), bencho (cabralorenzo/bencho, MIT, blocks + sounds, commit 2702ce8), watermelon-ui and make-interfaces-feel-better (WatermelonCorp/watermelon-platform, MIT, commit 7c7f7a0), animate-ui (imskyleen/animate-ui, MIT, commit a878289; SKILL.md split losslessly), unstill (pointer only; no public repo, licence not stated, no code bundled).
