# Provenance: design-impeccable

- Upstream: pbakaus/impeccable, Claude build `.claude/skills/impeccable`, version 4.13.18.
  Taken from the clone at commit a298c52 (that checkout printed a warning but worked). The
  build is byte-identical to the standalone `~/.claude/skills/impeccable` copy.
- Licence: Apache-2.0. `LICENSE.md` and `NOTICE.md` are copied from the upstream repo root.
- Kept from the previous 4.13.1 module copy (not in 4.13.18):
  - `agents/` (five Codex subagent definitions, `impeccable_*.toml`, and `openai.yaml`)
  - `reference/foundations.md`
- Frontmatter: `name: Design Impeccable` and the description are kept from the 4.13.1 module, so
  the designer router and index still resolve it. `metadata.version` is now 4.13.18.
- Previous 4.13.1 copy: backed up in `scratch/pass15/backup_design-impeccable_4.13.1`.
