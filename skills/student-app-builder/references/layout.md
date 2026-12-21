# Default project layout

```
my-app/
  INTENT.md  SPEC.md  PLAN.md  DECISIONS.md  CHANGELOG.md  README.md
  package.json              scripts: dev, build, test
  tsconfig.json
  scripts/build.ts          Bun.build -> dist/web/index.html (single file), then package
  neutralino.config.json    desktop shell (or capacitor.config.ts for phone)
  src/
    ui/                     HTML screens, small TS modules, Tailwind input.css
    ui/graph.ts             OPTIONAL: vis-network views (lazy-loaded)
    agent/                  loop, system prompt loading, step limit
    tools/                  one file per tool; each exports name, zod schema (if used), run()
    providers/              OpenAI-compatible client, settings
    schemas/                OPTIONAL: zod schemas for settings, model replies, imports
    storage/                SQLite access, migrations/, settings (one place only)
    storage/vectors.ts      OPTIONAL: sqlite-vec embeddings + search
    native/                 adapter for Neutralino/Capacitor calls (files, dialogs)
  prompts/                  system prompts as text files
  tests/                    bun tests + mock-model server
  helper/                   OPTIONAL local helper (own phase, see app-stack-guide)
```

Rules of thumb
- One tool per file; every tool declares whether it is risky and whether it needs confirmation.
- Only `storage/` touches persistent data; only `native/` touches shell-specific APIs, so the web core runs in both Neutralino and Capacitor.
- Anything a student must configure lives in a settings screen, not in code.
