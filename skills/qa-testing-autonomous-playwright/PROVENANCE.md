# Provenance: qa-testing-autonomous-playwright

- Upstream: lackeyjb/playwright-skill
- Compared against (2026-12-04): lackeyjb/playwright-skill @ dd47a6a 2026-08-14
- License: not recorded in tree (check upstream)
- Local changes: compact router + lazy `references/` (Pass 1); 3-way upstream updates, encoding repair, link repairs, oversized modules split into `references/` (Pass 2). Gates and instructions moved verbatim, never removed.
- Update rule: diff upstream against this tree per file (local==base -> take upstream; both changed -> 3-way merge); never overwrite wholesale.
