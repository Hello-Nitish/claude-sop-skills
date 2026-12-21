## Performance Testing Checklist

Before committing filter changes:

### Startup Time
- [ ] Benchmark with `hyperfine 'rtk <cmd>' --warmup 3`
- [ ] Verify <10ms mean time
- [ ] Check variance (σ) is small (<1ms)
- [ ] Compare against baseline (regression <2ms)

### Memory Usage
- [ ] Profile with `/usr/bin/time -l rtk <cmd>`
- [ ] Verify <5MB resident set size
- [ ] Compare against baseline (regression <1MB)

### Token Savings
- [ ] Run `cargo test test_token_savings`
- [ ] Verify all filters achieve ≥20% savings
- [ ] Check real fixtures used (not synthetic)

### Binary Size
- [ ] Check `ls -lh target/release/rtk`
- [ ] Verify <5MB stripped binary
- [ ] Run `cargo bloat --release --crates` if >5MB

