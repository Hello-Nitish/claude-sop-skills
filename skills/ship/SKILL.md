---
name: ship
description: "Build, commit, push & version bump workflow - automates the complete release cycle - NOT for: local save points or rollback (version-control)."
allowed-tools: Read Write Edit Bash Grep Glob
---

# Ship Release

Systematic release workflow for RTK: build verification, version bump, changelog update, git tag, and push to trigger CI/CD.


## Pre-Release Checklist (Auto-Verified)

Before running `/ship`, verify:

### 1. Quality Checks Pass
```bash
cargo fmt --all --check    # Code formatted
cargo clippy --all-targets # Zero warnings
cargo test --all           # All tests pass
```

### 2. Performance Benchmarks Pass
```bash
hyperfine 'target/release/rtk git status' --warmup 3
# Should show <10ms mean time

/usr/bin/time -l target/release/rtk git status
# Should show <5MB maximum resident set size
```

### 3. Integration Tests Pass
```bash
cargo install --path . --force  # Install locally
cargo test --ignored            # Run integration tests
```

### 4. Git Clean State
```bash
git status  # Should show "nothing to commit, working tree clean"
```


## Map

| Section | Load |
|---|---|
| When to Use | [references/01-when-to-use.md](references/01-when-to-use.md) |
| Release Workflow | [references/03-release-workflow.md](references/03-release-workflow.md) |
| Post-Release Verification | [references/04-post-release-verification.md](references/04-post-release-verification.md) |
| Rollback Plan | [references/05-rollback-plan.md](references/05-rollback-plan.md) |
| Automated Release Script (Optional) | [references/06-automated-release-script-optional.md](references/06-automated-release-script-optional.md) |
| Release Frequency | [references/07-release-frequency.md](references/07-release-frequency.md) |
| Version History Reference | [references/08-version-history-reference.md](references/08-version-history-reference.md) |
| Common Issues | [references/09-common-issues.md](references/09-common-issues.md) |
| Security Considerations | [references/10-security-considerations.md](references/10-security-considerations.md) |
