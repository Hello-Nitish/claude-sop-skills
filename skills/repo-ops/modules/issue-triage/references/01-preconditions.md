## ✅ Preconditions

```bash
git rev-parse --is-inside-work-tree && gh auth status
```
If either fails, stop and explain what is missing (never hardcode owner/repo; always derive via `gh repo view`).

---
