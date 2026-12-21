## 🔍 Phase 1: Parallel Backlog Audit (Always Runs)

Run `gh` metadata queries in a single batch (use `--jq` / `rtk` to prevent context flooding):

```bash
gh repo view --json nameWithOwner -q .nameWithOwner
gh issue list --state open --limit 100 --json number,title,author,createdAt,updatedAt,labels,assignees,body,comments
gh pr list --state open --limit 50 --json number,title,body
gh issue list --state closed --limit 20 --json number,title,labels,closedAt
gh api "repos/{owner}/{repo}/collaborators" --jq '.[].login'
```
*Collaborator Fallback* (if 403/404): `gh pr list --state merged --limit 10 --json author --jq '.[].author.login' | sort -u`. Remember `author` is `{login: "..."}` — always extract `.author.login`.

### 6-Dimension Scoring Rules
1. **Categorize** (existing labels win over keyword inference): `Bug` (`crash|error|fail|broken|regression`), `Feature` (`add|implement|support|feat:`), `Enhancement` (`improve|optimize|refactor`), `Question/Docs` (`how|why|docs`), `Duplicate Candidate`.
2. **Cross-Ref PRs**: Regex-scan PR bodies for `(fixes|closes|resolves)\s+#(\d+)` (case-insensitive). Flag issues linked to already-merged PRs as **`PR merged → close`**.
3. **Duplicate Detection**: Strip prefixes (`bug:`, `[feat]`), lowercase, compute **word Jaccard similarity** (`|A ∩ B| / |A ∪ B|`, ignoring stopwords `a, the, is, in, of, for, to, with, on, at, by`). Flag `>60%` title overlap (or `>50%` body keyword overlap) across open + last 20 closed issues.
4. **Risk Level**:
   - 🔴 **Red**: `CVE|vulnerability|injection|auth bypass|security|exploit|credentials|leak|RCE|XSS`
   - 🟡 **Yellow**: `breaking change|migration|deprecation|remove API|incompatible`
   - 🟢 **Green**: Standard backlog items
5. **Staleness**: `>30 days` since `updatedAt` (fallback `createdAt`) = **Stale**; `>90 days` = **Very Stale**. Flag ages `>30d` in **bold**.
6. **Recommended Actions**: `Accept & Prioritize`, `Label needed`, `Comment needed`, `Linked to PR`, `Duplicate candidate (#N)`, `Close candidate` (**NEVER auto-suggest close for collaborator-authored issues**), `PR merged → close`.

### Output Format (5 Tables + Summary)
Render exact 5-table schema from [`references/output-contract.md`](output-contract.md): `Critical (Red Risk)`, `Linked to PR`, `Active`, `Duplicate Candidates`, `Stale`, plus `Summary` counts & quick wins. (If `0` open issues, output `No open issues.` and stop).
Copy full Markdown report to clipboard cross-platform (PowerShell `Set-Clipboard` / `clip.exe` on Windows; `pbcopy`/`xclip`/`wl-copy` on POSIX).

---
