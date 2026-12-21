# Provenance: security

- Upstream: composite: trailofbits/skills, prompt-security/clawsec, claude-world/claude-skill-antivirus, better-auth skills
- Compared against (2026-12-04): openai/skills @ 49f948f 2026-06-23; prompt-security/clawsec @ 98d5360 2026-12-01; rtk-ai/rtk @ c089965 2026-12-01; trailofbits/skills @ 149d7b2 2026-11-12
- License: not recorded in tree (check upstream)
- Modules traced to upstream: 5 (5 identical or near-identical, rest reconciled or locally adapted)
- Local changes: compact router + lazy `references/` (Pass 1); 3-way upstream updates, encoding repair, link repairs, oversized modules split into `references/` (Pass 2). Gates and instructions moved verbatim, never removed.
- Update rule: diff upstream against this tree per file (local==base -> take upstream; both changed -> 3-way merge); never overwrite wholesale.
