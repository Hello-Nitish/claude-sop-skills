---
name: test-strategy
description: Test strategy, risk matrix calculation, test plan authoring, case design rubrics, runner execution, and defect triage workflows.
---

# 📋 Test Strategy, Planning & Defect Triage

This guide outlines the systematic methodology for designing test strategies, authoring test plans, executing suites, and triaging defects.

---

## 1. Risk-Based Testing Assessment

Before writing tests, evaluate components across two dimensions: **Probability of Failure** and **Business Impact**.

```mermaid
quadrantChart
    title Risk Prioritization Matrix
    x-axis Low Probability --> High Probability
    y-axis Low Impact --> High Impact
    quadrant-1 🔴 CRITICAL RISK (Mandatory 100% E2E + Unit + Security)
    quadrant-2 🟡 HIGH RISK (Unit + Integration + Regression Gates)
    quadrant-3 🟢 LOW RISK (Sanity / Smoke Tests Only)
    quadrant-4 🟠 MEDIUM RISK (Targeted Unit & Boundary Tests)
```

| Risk Level | Target Scope | Mandatory Test Types | Coverage Target |
| :--- | :--- | :--- | :---: |
| **🔴 Critical** | Auth, billing, payment processing, PII storage, core state mutations | Unit, Integration, API Contract, E2E, Security, Concurrency | ≥ 95% branch coverage |
| **🟡 High** | Business workflows, search algorithms, report generation, API routing | Unit, Integration, API Contract, Regression | ≥ 85% branch coverage |
| **🟠 Medium** | Non-critical UI screens, marketing pages, email notifications | Unit, Playwright UI checks, Accessibility (a11y) | ≥ 75% statement coverage |
| **🟢 Low** | Static documentation, dev utilities, internal admin tools | Smoke / Sanity verification | Basic sanity passing |

---

## 2. Test Plan Specification Template (`test_plan.md`)

When executing `/testing plan [target]`, generate this artifact at `<Artifact Directory>/test_plan.md`:

```markdown
# 📋 Test Plan: [Feature / Target Name]

## 1. Executive Summary & Scope
- **Target**: [Module, Service, or Full Application]
- **Risk Level**: [Critical / High / Medium / Low]
- **Objectives**: [What guarantees must this test suite provide?]
- **Non-Goals / Exclusions**: [What is explicitly out of scope?]

## 2. Environment & Prerequisites
- **Runtimes**: [e.g. Node.js v22, Python 3.12, Rust 1.82]
- **Test Frameworks**: [e.g. Vitest, Playwright, pytest, k6]
- **Mock Services & Containers**: [e.g. Ephemeral SQLite, MSW, WireMock]

## 3. Test Cases Matrix

| Test ID | Category | Description | Preconditions | Input / Action | Expected Result | Pass Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-FUNC-01` | Functional / Unit | Boundary test for max cart items | Authenticated user | Add 101st item to cart | ValidationError thrown | HTTP 422 with message |
| `TC-FUNC-02` | Functional / API | Order creation idempotency | Valid order payload | Send identical POST twice | 1st: 201, 2nd: 200 with same ID | No duplicate DB row |
| `TC-PERF-01` | Non-Functional / Load | Peak catalog query throughput | 500 concurrent users | GET /products for 5 min | p95 < 250ms, 0% error | Latency threshold met |
| `TC-SEC-01` | Non-Functional / Security | SQL Injection on search filter | Running API | Query: `' OR 1=1 --` | Treated as literal search string | Zero unhandled errors |
| `TC-A11Y-01` | Non-Functional / a11y | Keyboard navigation on checkout | Open checkout dialog | Press Tab through all inputs | Visible focus ring on all | Axe scan zero errors |

## 4. Execution Schedule & Gate Criteria
- Unit & Integration Gates: Must pass before code merge.
- Playwright E2E & a11y Gates: Must pass on preview dev server.
- Performance & Security Gates: Executed prior to production release.
```

---

## 3. Test Execution & The Iron Law Verification Gate

Always execute test commands with `rtk` to filter redundant logs while preserving assertion errors and stack traces:

```bash
# 1. Unit & Integration Suites
rtk npm test -- --run
rtk pytest -v
rtk cargo test

# 2. End-to-End User Journeys
rtk npx playwright test

# 3. Static Type & Lint Gates
rtk npx tsc --noEmit
rtk npx eslint .
```

### The 5-Step Proof Gate
1. **IDENTIFY**: What command specifically exercises the target code?
2. **RUN**: Execute the FULL command cleanly in the current turn.
3. **READ**: Inspect exit code and failure count (exit code must be `0`).
4. **VERIFY**: Confirm all expected tests actually ran (not skipped or bypassed).
5. **ONLY THEN**: Make any completion assertion.

---

## 4. Test Execution Report Template (`test_report.md`)

When testing concludes, emit `<Artifact Directory>/test_report.md`:

```markdown
# 🧪 Test Execution & Verification Report

## 1. Executive Summary
- **Target**: [Feature / Module Name]
- **Status**: [PASSED ✅ / FAILED ❌ / BLOCKED ⚠️]
- **Date / Timestamp**: [ISO 8601 UTC]
- **Total Tests Run**: [N] | **Passed**: [P] | **Failed**: [F] | **Skipped**: [S]

## 2. Test Execution Breakdown

### Functional Verification
- [x] Unit Tests: [X/X passed] (Coverage: [XX]%)
- [x] Integration Tests: [X/X passed]
- [x] API Contract Tests: [X/X passed]
- [x] Playwright E2E Tests: [X/X journeys verified]
- [x] Cross-Browser Checks: [Chromium / Firefox / WebKit verified]

### Non-Functional Verification
- [x] Performance: p50 = [X]ms, p95 = [Y]ms, p99 = [Z]ms (Target: < 300ms)
- [x] Security: OWASP Top 10 SAST audit clean; 0 secrets leaked; 0 injection vectors.
- [x] Accessibility (a11y): WCAG 2.2 AA compliant; 0 violations reported by axe-core.
- [x] Resource Utilization: Monitored 1,000 operations; 0 memory leaks detected.
- [x] Internationalization (i18n): UTF-8 & CJK strings pass; text expansion safe.

## 3. Defect Triage & Resolution Log (If any failures occurred)
| Defect ID | Description | Root Cause | Surgical Fix Applied | Re-test Status |
| :--- | :--- | :--- | :--- | :--- |
| `BUG-01` | Null pointer on empty cart checkout | Missing optional chaining in `cart.ts:42` | Added null guard and test case | Passed ✅ |
```
