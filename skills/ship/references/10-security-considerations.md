## Security Considerations

**Before releasing**:
- [ ] No secrets in code (API keys, tokens)
- [ ] No `.env` files committed
- [ ] Dependencies scanned (`cargo audit`)
- [ ] Shell injection vulnerabilities reviewed
- [ ] Cross-platform shell escaping tested

**Dependency audit**:
```bash
cargo install cargo-audit
cargo audit

# Example output:
# Crate: some-crate
# Version: 0.1.0
# Warning: vulnerability found
# Advisory: CVE-2024-XXXXX
```

If vulnerabilities found:
```bash
# Update vulnerable dependency
cargo update some-crate

# Verify fix
cargo audit

# Re-run quality checks
cargo test --all
```
