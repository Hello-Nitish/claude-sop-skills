---
name: non-functional-testing
description: Detailed non-functional testing discipline playbooks covering Performance, Load, Stress, Security, Penetration, Reliability, Chaos, Usability, Accessibility (WCAG 2.2 AA), Scalability, Memory, Maintainability, i18n, and Compliance testing.
---

# ⚡ Non-Functional Testing Playbooks & Quality Standards

This guide provides operational procedures, configurations, and verification criteria for all eight non-functional testing disciplines.

---

## 1. Performance, Load & Stress Testing Playbook

### Objectives & Metric Targets
- **p50 (Median) Response Time**: `< 100ms` for API reads, `< 250ms` for transactional writes.
- **p95 Response Time**: `< 300ms`.
- **p99 Response Time**: `< 500ms`.
- **Throughput**: System handles expected peak Requests Per Second (RPS) with `0.00%` error rate.
- **Core Web Vitals (Web Frontend)**:
  - Largest Contentful Paint (LCP): `< 2.5s`
  - Interaction to Next Paint (INP): `< 200ms`
  - Cumulative Layout Shift (CLS): `< 0.1`

### k6 Load Testing Script Example
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '1m', target: 50 },  // Ramp-up to 50 users
    { duration: '3m', target: 50 },  // Steady-state load
    { duration: '1m', target: 150 }, // Stress spike to 150 users
    { duration: '1m', target: 0 },   // Cool-down
  ],
  thresholds: {
    http_req_duration: ['p(95)<300', 'p(99)<500'], // 95% of requests under 300ms
    http_req_failed: ['rate<0.01'],                 // Error rate < 1%
  },
};

export default function () {
  const res = http.get('http://localhost:3000/api/v1/products');
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response under 300ms': (r) => r.timings.duration < 300,
  });
  sleep(1);
}
```

---

## 2. Security & Penetration Testing Playbook

### OWASP Top 10 Attack Surface Audit

#### A. Injection (SQLi, Command Injection, Template Injection)
- **Fuzz Inputs**: Pass SQL syntax delimiters (`'`, `"`, `;`, `--`, `/*`) and shell operators (`|`, `&&`, `;`, `` ` ``) into all query parameters and form fields.
- **Defense Verification**: Ensure parameter binding / prepared statements are strictly utilized. Verify zero dynamic string concatenation in queries or shell execution calls.

#### B. Broken Authentication & Session Management
- **Token Invalidation**: Confirm tokens are revoked and rejected upon logout.
- **Cookie Security**: Ensure session cookies have `Secure`, `HttpOnly`, and `SameSite=Lax` or `Strict` flags enabled.
- **Brute Force Protection**: Verify rate limiting responds with HTTP `429 Too Many Requests` after 5 failed login attempts within 60 seconds.

#### C. Broken Access Control (IDOR & Privilege Escalation)
- **IDOR Check**: Access user A's private entity (`/api/documents/doc_123`) using user B's authentication token. Assert system returns `403 Forbidden` or `404 Not Found`.
- **Role Escalation**: Attempt administrative actions using a standard member role token. Assert rejection.

#### D. Secret Leakage & Supply-Chain Security
- Audit code for hardcoded secrets:
  ```bash
  # Check for API keys, tokens, or private keys
  git grep -E -i "(api_key|secret|password|bearer|private_key)\s*[:=]\s*['\"][A-Za-z0-9_\-]{16,}['\"]"
  ```
- Scan all third-party dependencies and scripts using [`/claude-skill-antivirus`](../../../security/modules/agent-skill-antivirus/SKILL.md).

---

## 3. Reliability, Resilience & Chaos Testing Playbook

### Failure Injection Scenarios
1. **Database Dropping**: Temporarily kill or pause the database container while the web server is running.
   - *Expected Result*: Server returns friendly `503 Service Unavailable` with retry headers; no unhandled process crashes; automatically reconnects once DB resumes.
2. **Slow Downstream Dependencies**: Introduce 5-second artificial latency to external payment/shipping APIs.
   - *Expected Result*: Circuit breaker trips after threshold (e.g. 5 timeouts); returns cached/fallback response without locking up worker threads.
3. **Process Crash Recovery**: Send `SIGKILL` to active background worker processes.
   - *Expected Result*: Supervising process (Docker / PM2 / systemd) restarts worker immediately; unacknowledged message queue jobs are requeued and reprocessed.

---

## 4. Usability & Accessibility (a11y) Testing Playbook

### WCAG 2.2 AA Compliance Gate
Run automated accessibility audits using `@axe-core/playwright`:

```typescript
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test.describe('Accessibility (a11y) Verification', () => {
  test('landing page and dialogs have zero critical WCAG violations', async ({ page }) => {
    await page.goto('/');

    const accessibilityScanResults = await new AxeBuilder({ page })
      .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'])
      .analyze();

    expect(accessibilityScanResults.violations).toEqual([]);
  });
});
```

### Manual a11y Inspection Checklist
- **Keyboard Traversal**: Hit `Tab` continuously from page top to bottom.
  - Can every link, button, input, and modal close button be focused?
  - Does the active focus indicator (`:focus-visible`) provide clear visual contrast?
  - Can dropdown menus and modals be closed via the `Escape` key?
- **Color Contrast**:
  - Text contrast ratio ≥ `4.5:1` against background.
  - Large text (≥ 18pt or bold 14pt) ≥ `3.0:1`.
  - Interactive icons and border controls ≥ `3.0:1`.

---

## 5. Scalability & Resource Utilization Testing Playbook

### Memory Leak & Heap Analysis
1. Record baseline heap snapshot using Node `--inspect` or Chrome DevTools.
2. Execute 1,000 iterations of the target operational workflow (e.g., render component, process message, open/close modal).
3. Force garbage collection (`global.gc()`).
4. Record second heap snapshot and compare:
   - Object counts (closures, DOM nodes, event listeners, array buffers) must return to baseline ± 2%.
   - Any monotonic upward slope in retained heap size indicates an unreleased listener, global map, or circular reference.

### Socket & Connection Pool Limits
- Verify that active database connections do not exceed pool limits (e.g., max 20 connections).
- Ensure all HTTP client requests utilize connection pooling (keep-alive) and do not create dangling sockets.

---

## 6. Maintainability & Code Quality / Static Analysis Playbook

### Static Analysis Commands
```bash
# Type verification (zero tolerance for 'any' casts)
rtk npx tsc --noEmit
rtk mypy --strict .

# Linting & code health
rtk npx eslint . --max-warnings 0
rtk ruff check .

# Dead code & unused dependency audit
rtk npx knip
rtk cargo machete
```

### Cyclomatic Complexity Limits
- Any function with cyclomatic complexity `> 15` must be refactored into smaller, cohesive helper functions.

---

## 7. Internationalization (i18n) & Localization (l10n) Playbook

### UTF-8 & Unicode Stress Testing
Pass dynamic UTF-8 strings into all input fields:
```text
CJK Characters: 測試數據 / テストデータ / 테스트 데이터
Arabic (RTL): بيانات الاختبار
Accents & Diacritics: Café, España, Zürich, façade
Emoji & Multi-byte: 🚀 🧪 🌟 🧑🏽‍💻
Special Symbols: € $ ¥ ₹ £ © ® ™
Zero-Width Characters: Zero-width joiner & spaces
```

### Text Expansion & Layout Integrity
- German translations expand by 30–40% compared to English.
- Verify that buttons, card headers, and navigation bars do not truncate text or break out of CSS containers when string length increases by 40%.

---

## 8. Compliance, Data Privacy & Audit Trail Playbook

### Privacy Invariants
1. **Zero Secret / PII Leaks in Logs**:
   - Inspect application log output to ensure passwords, session tokens, social security numbers, credit card CVVs, and email addresses are masked (`***` or `[REDACTED]`).
2. **GDPR Right to be Forgotten**:
   - Deleting a user account permanently removes or cryptographically anonymizes personal data across all database tables, caches, and backups.
3. **Audit Trail Immutability**:
   - Verify that critical state changes generate append-only audit records with ISO 8601 UTC timestamps, user IDs, IP addresses, and previous/new state diffs.

---

## 9. Compatibility Testing Playbook (Cross-Browser, OS & Device)

### Core Objective
Ensure the application runs smoothly and identically across diverse environments without layout degradation or functional failure.

### Compatibility Matrix
1. **Browser Engines**:
   - Chromium (Chrome, Edge, Opera, Brave)
   - Gecko (Firefox)
   - WebKit (Safari, iOS Mobile Safari)
2. **Device Form Factors & Viewports**:
   - Mobile: `375x667` (iOS SE), `390x844` (iPhone 14/15), `412x915` (Pixel/Samsung)
   - Tablet: `768x1024` (iPad Mini), `820x1180` (iPad Air)
   - Desktop: `1280x800` (Laptop standard), `1920x1080` (Full HD), `2560x1440` (QHD)
3. **Operating Systems**:
   - Windows 11 / 10
   - Linux (Ubuntu / Debian / Alpine runtimes)
   - macOS (Intel & Apple Silicon)
4. **Input Modalities**:
   - Mouse & keyboard (hover states, focus traversal)
   - Touchscreen gestures (tap, swipe, pinch-to-zoom)
   - Hybrid laptop/tablet transitions
