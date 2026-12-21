# Provenance: anti-hallucinate

- Upstream: instantx-research/anthropic-anti-hallucinate-skills (probable; content diverged)
- Compared against (2026-12-04): instantx-research/anthropic-anti-hallucinate-skills @ 8c4c321 2026-04-18
- License: not recorded in tree (check upstream)
- Local changes: compact router + lazy `references/` (Pass 1); 3-way upstream updates, encoding repair, link repairs, oversized modules split into `references/` (Pass 2). Gates and instructions moved verbatim, never removed.
- Update rule: diff upstream against this tree per file (local==base -> take upstream; both changed -> 3-way merge); never overwrite wholesale.
