---
name: testing
description: 'Software testing and QA suite: functional (unit, integration, E2E, UAT), non-functional (performance/CWV, security, WCAG 2.2, compatibility), change-related (smoke, sanity, regression), and black/white/gray-box. Enforces property fuzzing, equivalence partitioning, flake-free waits, and Iron Law proof.'
argument-hint: "[quick|property|e2e|cwv|ci|functional|non-functional|change|all|plan|audit] [target]"
---

# 🧪 Testing — 4-Pillar Software QA Suite

**Load only the target module in `modules/`** matching your test tier, and wrap heavy runner logs via `rtk` / [`/context-mode`](../context-mode/SKILL.md).

## ⚡ Fast-Path Execution Commands

| Command | SLA / Engine | Scope | Target Artifact / Output |
| :--- | :--- | :--- | :--- |
| **`/testing quick [target]`** | `<15s` (`rtk`) | Unit & smoke tests touching modified paths | Direct terminal exit code `0` & counts |
| **`/testing property [target]`** | [`property-based-testing`](modules/property-based-testing/SKILL.md) | Automated invariant fuzzing (`Hypothesis`, `fast-check`, `proptest`) | `<Artifact Dir>/property_test_report.md` |
| **`/testing e2e [target]`** | [`/qa-testing-autonomous-playwright`](../qa-testing-autonomous-playwright/SKILL.md) | User flows, console/network trap (save large snapshots to file!) | `<Artifact Dir>/e2e_test_report.md` |
| **`/testing cwv [target]`** | [`web-performance`](modules/web-performance/SKILL.md) | Performance budgets: **LCP < 2.5s · INP < 200ms · CLS < 0.1** | `<Artifact Dir>/cwv_report.md` |
| **`/testing ci [target]`** | [`gh-fix-ci`](modules/gh-fix-ci/SKILL.md) | Automated GitHub Actions failure diagnosis & surgical fix | Patched CI & green run proof |
| **`/testing functional`** | [`functional-testing`](modules/functional-testing/SKILL.md) | Level 1–4: Unit, Integration, System/E2E, UAT (Gherkin BDD) | `<Artifact Dir>/functional_test_report.md` |
| **`/testing non-functional`** | [`non-functional-testing`](modules/non-functional-testing/SKILL.md) | Load/Stress (k6), OWASP Top 10, WCAG 2.2 AA (`@axe-core`), Matrix | `<Artifact Dir>/non_functional_report.md` |
| **`/testing change`** | [`change-related-testing`](modules/change-related-testing/SKILL.md) | Smoke (BVT), Sanity (post-patch), Full Regression | `<Artifact Dir>/change_test_report.md` |
| **`/testing plan \| audit \| all`** | [`test-strategy`](modules/test-strategy/SKILL.md) | Risk matrix (`test_plan.md`), flake audit, or 360° `test_report.md` | `<Artifact Dir>/test_report.md` |

## 🛡️ Non-Negotiable Testing Invariants

1. **The Iron Law**: *NO COMPLETION CLAIMS WITHOUT FRESH RUNNER OUTPUT (exit code `0`) IN THIS TURN.* Ban *"should pass"*, *"looks fixed"*.
2. **Red-Green TDD ([`/superpowers`](../superpowers/SKILL.md))**: For bugfixes & features, write a failing test first, verify failure, apply surgical fix, confirm green.
3. **Zero Flakiness**: Strictly ban arbitrary `sleep()`/`setTimeout()`. Use event-driven waits or condition polling (`condition-based-waiting`).
4. **Hermetic Isolation**: Transaction rollbacks, `:memory:` DBs, mocked external HTTP (MSW/WireMock) — zero order dependencies.
5. **≥50% Negative & Boundary Priority**: Dedicate half of all cases to invalid inputs, nulls, timeouts, and overflows:

| Type | Valid Partition | Boundary & Edge Values to Assert |
| :--- | :--- | :--- |
| **Int $[1, 100]$** | $1 \le n \le 100$ | $0, 1, 2, 99, 100, 101, -1, \text{MAX\_INT}$ |
| **String $(1..64)$** | $1 \le \text{len} \le 64$ | `""`, `1`, `64`, `65` chars, Unicode/emoji, SQL/HTML injection |
| **Array $[1..K]$** | $1 \le \text{len} \le K$ | `null`, `[]`, `[x]`, capacity $K$, capacity $K+1$ |
| **Time $[T_0, T_1]$** | Inside window | $T_0 - 1\text{ms}$, $T_0$, $T_1$, $T_1 + 1\text{ms}$, leap day, DST boundary |

## ⚙️ Runners & Debugging

Test commands, browser debugging and Android devices: [references/runners-and-debugging.md](references/runners-and-debugging.md).

- **Execution & Visibility Reference**: [`modules/execution-visibility/SKILL.md`](modules/execution-visibility/SKILL.md) (Manual vs Automated · Black-Box vs White-Box vs Gray-Box + Gray-Box SQL assertions).
- **Security & Version Control**: pair pre-release tests with [`/security fast`](../security/SKILL.md); isolate regressions with [`/version-control bisect`](../version-control/SKILL.md) and revert failing phases with `/version-control rollback`.
