---
name: change-related-testing
description: Operational playbooks and decision frameworks for Change-Related Testing, specifically Smoke Testing, Sanity Testing, and Regression Testing.
---

# 🔄 Change-Related Testing: Smoke, Sanity & Regression

Change-related testing is triggered whenever developers modify code, introduce patches, refactor components, or deploy new builds. Its purpose is to verify that changes achieve their intended result without causing collateral regressions.

```mermaid
flowchart TD
    TRIGGER["Code Change / Patch / Deployment"] --> DECIDE{"What type of change was made?"}
    
    DECIDE -- "New Build / Deployment" --> SMOKE["1. Smoke Testing (BVT)\nShallow & Wide: Verifies build stability\n(Health checks, DB connect, core routes)"]
    DECIDE -- "Targeted Bugfix / Minor Patch" --> SANITY["2. Sanity Testing\nDeep & Narrow: Verifies specific fix works\n(Direct module & caller validation)"]
    DECIDE -- "Before PR / Release Gate" --> REGRESS["3. Regression Testing\nExhaustive: Verifies existing features didn't break\n(Impact analysis, suite re-run, Red-Green cycle)"]
    
    SMOKE --> |Pass| READY["Stable for Detailed Testing"]
    SMOKE --> |Fail| REJECT["Build Rejected / Rolled Back"]
    SANITY --> REGRESS
```

---

## 1. Smoke Testing (Build Verification Testing - BVT)

### Objective
A rapid, shallow, broad test suite executed immediately after a new build or deployment to determine whether the application is stable enough to undergo deeper, more intensive testing. If the smoke test fails, the build is immediately rejected.

### Characteristics
- **Breadth over Depth**: Touches every critical component at the surface level.
- **Execution Time**: Must complete in under 2 minutes.
- **Automation**: Fully automated in CI/CD pipelines as the first deployment gate.

### Smoke Test Checklist
1. **Service Liveness & Readiness**:
   - `GET /health` or `GET /live` returns HTTP `200` with status `"UP"`.
2. **Database & Infrastructure Connectivity**:
   - Connection pool to primary PostgreSQL / MySQL / MongoDB initialized.
   - Redis cache cluster reachable within `< 50ms`.
3. **Core Entrypoints Render Cleanly**:
   - Web application landing page returns HTTP `200` with valid HTML.
   - Bundle scripts (`main.js`, `style.css`) load without HTTP 404 or MIME type errors.
   - Zero fatal JavaScript console errors on initial load.
4. **Primary Authentication Path**:
   - User login endpoint accepts valid credentials and returns a valid session token.

### Smoke Test Script (Bash / CLI)
```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== SMOKE TEST: Running Build Verification Tests ==="

# 1. Healthcheck
STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/health)
if [ "$STATUS" -ne 200 ]; then
  echo "❌ FAILED: Health endpoint returned $STATUS"
  exit 1
fi
echo "✓ Health endpoint OK (200)"

# 2. Database Ping
DB_STATUS=$(curl -s http://localhost:3000/api/v1/status | jq -r '.database.status')
if [ "$DB_STATUS" != "connected" ]; then
  echo "❌ FAILED: Database not connected"
  exit 1
fi
echo "✓ Database connected"

# 3. Homepage Render
HOME_TITLE=$(curl -s http://localhost:3000 | grep -o "<title>[^<]*" | cut -d'>' -f2)
echo "✓ Homepage loaded with title: $HOME_TITLE"

echo "=== SMOKE TEST PASSED: Build is stable for testing ==="
```

---

## 2. Sanity Testing (Focused Post-Fix Verification)

### Objective
A fast, focused, and deep check performed after a minor bugfix or code tweak to prove that the specific defect has been resolved, without running the entire exhaustive test suite.

### Characteristics
- **Depth over Breadth**: Deeply verifies the specific component, class, or endpoint that was modified.
- **Unscripted & Semi-Formal**: Often combines automated unit checks with quick manual or API exploratory checks.
- **Pre-Regression Gate**: Confirms the fix works in isolation before triggering expensive regression pipelines.

### Sanity Test Workflow
1. **Target the Fix**: Identify the exact function, API route, or UI element modified.
2. **Execute Reproduction Test**: Run the test specifically written to catch the original defect.
3. **Inspect Immediate Callers**: Check direct upstream and downstream dependencies for unexpected side-effects.
4. **Pass / Proceed**: If sanity passes, hand off to regression testing. If it fails, return immediately to debugging.

### Sanity Test Example (Vitest / Targeted Execution)
```bash
# Run only tests related to the specific bugfix (e.g. cart checkout calculation)
rtk npm test -- src/services/pricing.test.ts -t "coupon discount overflow"
```

---

## 3. Regression Testing

### Objective
Systematic re-execution of previously passing test suites to ensure that recent code modifications, refactorings, or environment upgrades have not introduced unintended defects into existing features.

### The Red-Green Bug Reproduction Invariant
Whenever fixing a reported bug:
1. **Step 1 (RED)**: Write an automated test reproducing the exact failure before modifying production code. Execute it and confirm it FAILS.
2. **Step 2 (GREEN)**: Apply the minimal, surgical patch to fix the defect.
3. **Step 3 (CONFIRM)**: Re-run the test and confirm it PASSES with exit code 0.
4. **Step 4 (FULL REGRESSION)**: Run the complete regression suite to prove zero unintended breakage.

### Impact-Based Regression Suite Sizing
Instead of blindly running 10,000 tests on every single 1-line change, classify regression suites by impact:

| Regression Level | Trigger | Test Scope | Execution Target |
| :--- | :--- | :--- | :--- |
| **Selective Regression** | Isolated single-module feature or bugfix | Affected module tests + direct integration dependents | `< 3 minutes` |
| **Regional Regression** | Core service refactor, shared utility change, ORM migration | All services in that business domain + API contracts | `< 10 minutes` |
| **Full / Complete Regression** | Major release candidate, architectural shift, dependency upgrade | 100% of Unit, Integration, API, and Playwright E2E suites | Overnight / Pre-release CI |

### Regression Command Examples
```bash
# Selective regression via git diff detection
rtk npm test -- --changedSince=origin/main

# Full regression across all unit, integration, and e2e suites
rtk npm test -- --run
rtk npx playwright test
```
