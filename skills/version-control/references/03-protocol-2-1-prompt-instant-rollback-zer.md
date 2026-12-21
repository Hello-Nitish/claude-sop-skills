## ⏪ Protocol 2: 1-Prompt Instant Rollback (Zero-Loss Restore)

When the user says *"switch back to the previous version"*, *"revert last phase"*, *"go back to v1"*, or *"undo that update"*:

1. **Snapshot Current State FIRST (Safety Ref)**:
   Create a timestamped safety branch (and capture uncommitted/untracked files if dirty) BEFORE moving `HEAD`, so you can even jump forward again if needed:
   ```bash
   git branch recovery/before-rollback-<YYYYMMDD-HHMMSS>
   # If dirty working tree exists, capture untracked + modified work onto recovery branch or stash:
   git stash push -u -m "recovery-before-rollback-<YYYYMMDD-HHMMSS>"
   ```
2. **Resolve Target Version / Phase**:
   Inspect save points (`git tag -l "ckpt/*" --sort=-creatordate`, `git tag -l "v*" --sort=-v:refname`, `git log --oneline -15`). Pick the explicit tag/version requested, or default to the immediately preceding `ckpt/*` / commit (`HEAD~1`).
3. **Switch Cleanly**:
   - **Local project / unpushed work**: `git reset --hard <target-ref>`
   - **Shared/pushed branch (preserve remote history)**: `git revert --no-commit <target-ref>..HEAD && git commit -m "revert: restore <target-ref>"`
4. **Verify & Confirm**:
   Re-run smoke/unit tests (`rtk test`) and report:
   - **Restored Version/Tag & SHA**
   - **Recovery Branch/Stash Name** (how to return to the pre-rollback state if needed)
   - **Test Verification Status**

---
