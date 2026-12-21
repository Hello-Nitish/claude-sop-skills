## 🛡️ Protocol 1: Agentic Save-Point Loop (Maintain Versions Per Phase)

Before starting a new project phase, multi-file refactor, migration, or parallel agent wave:
1. **Ensure Local Repo Exists**: Run `git rev-parse --is-inside-work-tree`. If not a Git repo, initialize cleanly (`git init -b main`), add standard `.gitignore` (`node_modules/`, `dist/`, `.next/`, `.env*`, `__pycache__/`, `.venv/`, `*.pem`), and commit `chore: baseline checkpoint` + tag `ckpt/baseline`.
2. **Pre-Phase Save Point**: If working tree has changes before a risky phase, snapshot them first (`git add -A && git commit -m "chore: pre-<phase> save point"`) and tag `ckpt/pre-<phase>` (or `ckpt/<phase>-done` after green tests).
3. **Slice → Verify → Commit Cycle**:
   ```
   Implement atomic slice (~100-300 lines) → Run tests (rtk) → Check secrets → Atomic Commit + ckpt/ tag → Next slice
   ```
4. **Pre-Commit Secret & Hygiene Check**:
   ```bash
   git diff --staged -i -G'password|secret|api_key|token' --name-only   # Must return empty!
   ```
   Separate formatting/refactors from features; use `<type>: <why>` (`feat|fix|refactor|test|docs|chore`).

---
