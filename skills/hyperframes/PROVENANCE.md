# Provenance: hyperframes

- Upstream: heygen-com/hyperframes
- Compared against (2026-12-04): heygen-com/hyperframes @ 163b6be 2026-12-04
- License: not recorded in tree (check upstream)
- Modules traced to upstream: 8 (1 identical or near-identical, rest reconciled or locally adapted)
- Local changes: compact router + lazy `references/` (Pass 1); 3-way upstream updates, encoding repair, link repairs, oversized modules split into `references/` (Pass 2). Gates and instructions moved verbatim, never removed.
- Update rule: diff upstream against this tree per file (local==base -> take upstream; both changed -> 3-way merge); never overwrite wholesale.
