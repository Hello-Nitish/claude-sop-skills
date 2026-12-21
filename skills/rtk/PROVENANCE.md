# Provenance: rtk

- Upstream: rtk-ai/rtk
- Compared against (2026-12-04): rtk-ai/rtk @ c089965 2026-12-01
- License: not recorded in tree (check upstream)
- Modules traced to upstream: 3 (3 identical or near-identical, rest reconciled or locally adapted)
- Local changes: compact router + lazy `references/` (Pass 1); 3-way upstream updates, encoding repair, link repairs, oversized modules split into `references/` (Pass 2). Gates and instructions moved verbatim, never removed.
- Update rule: diff upstream against this tree per file (local==base -> take upstream; both changed -> 3-way merge); never overwrite wholesale.
