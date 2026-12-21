## Performance Optimization Priorities

**Priority order** (highest to lowest impact):

1. **🔴 LazyLock regex** (5-10ms per pattern if compiled at runtime)
2. **🔴 Remove startup I/O** (10-50ms for config file reads)
3. **🟡 Zero-copy processing** (1-2MB memory, 1-2ms startup)
4. **🟡 Minimal dependencies** (1-2MB binary, 2-5ms startup)
5. **🟢 Algorithm optimization** (varies, measure first)

**When in doubt**: Profile first with `flamegraph`, then optimize the hottest path.

