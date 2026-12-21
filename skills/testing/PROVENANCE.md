# Provenance: testing

- Upstream: composite: openai/skills, trailofbits/skills, addyosmani/agent-skills
- Compared against (2026-12-04): addyosmani/agent-skills @ 57d90c8 2026-12-02; openai/skills @ 49f948f 2026-06-23; trailofbits/skills @ 149d7b2 2026-11-12
- License: not recorded in tree (check upstream)
- Modules traced to upstream: 3 (3 identical or near-identical, rest reconciled or locally adapted)
- Local changes: compact router + lazy `references/` (Pass 1); 3-way upstream updates, encoding repair, link repairs, oversized modules split into `references/` (Pass 2). Gates and instructions moved verbatim, never removed.
- Update rule: diff upstream against this tree per file (local==base -> take upstream; both changed -> 3-way merge); never overwrite wholesale.
