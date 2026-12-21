## ⚡ Step 1: Connect Only When Needed

- If REA MCP tools are active, proceed directly to the target — do not run `doctor`/`setup` upfront.
- If tools are absent/blocked, inspect [`references/connection-and-recovery.md`](connection-and-recovery.md).
  - Diagnose: `npx -y rea-agents@latest doctor --client <client_id> --json` (never mutate setup or install JDK/Ghidra/JADX/Binwalk automatically; show read-only `--dry-run --json` plan first).
  - **CLI Zero-MCP Fallback (JS/ASAR)**:
    ```bash
    npx -y rea-agents@latest analyze-javascript-application /absolute/path/to/app --json
    ```

---
