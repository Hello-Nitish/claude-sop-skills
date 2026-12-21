# Provenance: mcp-builder

- Upstream: anthropics/skills
- Compared against (2026-12-04): anthropics/skills @ 6e83444 2026-12-01
- License: Apache-2.0 (see LICENSE)
- Local changes: compact router + lazy `references/` (Pass 1); 3-way upstream updates, encoding repair, link repairs, oversized modules split into `references/` (Pass 2). Gates and instructions moved verbatim, never removed.
- Update rule: diff upstream against this tree per file (local==base -> take upstream; both changed -> 3-way merge); never overwrite wholesale.
