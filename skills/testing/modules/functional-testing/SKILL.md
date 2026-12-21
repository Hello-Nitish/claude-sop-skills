---
name: functional-testing
description: Detailed functional testing discipline playbooks covering the 4 Levels of Functional Testing (Unit, Integration, System/E2E, Acceptance/UAT) and API Contract verification.
---

# 🎯 Functional Testing Playbooks: The 4 Levels of Testing

This guide provides concrete testing patterns, code templates, and execution standards for the four progressive levels of functional testing:
1. **Level 1: Unit Testing** (Individual functions, pure algorithms, isolated methods)
2. **Level 2: Integration Testing** (Inter-module communication, database persistence, API contracts)
3. **Level 3: System Testing / End-to-End** (Fully integrated application, real-world user journeys)
4. **Level 4: Acceptance Testing / UAT** (End-user scenarios, business requirements, Definition of Done)

---

## Level 1: Unit Testing Playbook

### Core Principle
Test one logical unit in complete isolation. Zero live network calls, disk I/O, or database connections.

### Boundary Value Analysis (BVA) Pattern
For any numerical, string, or collection input, construct test cases covering:
- **Minimum Value**: Exactly at the lower boundary (e.g. `min = 1`).
- **Below Minimum**: One below boundary (`min - 1 = 0` -> expected validation error).
- **Nominal Value**: Standard valid input within range.
- **Maximum Value**: Exactly at the upper boundary (e.g. `max = 100`).
- **Above Maximum**: One above boundary (`max + 1 = 101` -> expected validation error).
- **Null / Undefined / Empty**: Empty string `""`, `null`, `undefined`, empty array `[]`.

### TypeScript / Vitest Example
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { calculateDiscount } from './pricing';

describe('calculateDiscount() - Boundary Value Tests', () => {
  it('applies 0% discount when order quantity is at minimum boundary (1)', () => {
    expect(calculateDiscount(100, 1)).toBe(0);
  });

  it('throws ValidationError when order quantity is below minimum (0)', () => {
    expect(() => calculateDiscount(100, 0)).toThrow('Quantity must be >= 1');
  });

  it('applies 10% tier discount at exact tier boundary (10)', () => {
    expect(calculateDiscount(100, 10)).toBe(10);
  });

  it('applies 20% tier discount at maximum volume boundary (100)', () => {
    expect(calculateDiscount(100, 100)).toBe(20);
  });

  it('throws RangeError when quantity exceeds max allowable limit (1000)', () => {
    expect(() => calculateDiscount(100, 1001)).toThrow('Bulk limit exceeded');
  });
});
```

---

## 2. Component & Integration Testing Playbook

### Core Principle
Verify that multiple cooperating units work together correctly when integrated with persistence, caching, and serialization layers.

### Invariant: Ephemeral Isolation
- Never run integration tests against shared development databases.
- Use ephemeral in-memory instances (e.g. SQLite `:memory:`) or Dockerized testcontainers.
- Enforce transaction rollback after each test so tests remain independent of execution order.

### Python / Pytest & SQLAlchemy Example
```python
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from app.models import Base, User
from app.services.user_service import UserService

@pytest.fixture
def db_session():
    engine = create_engine('sqlite:///:memory:')
    Base.metadata.create_all(engine)
    Session = sessionmaker(bind=engine)
    session = Session()
    yield session
    session.rollback()
    session.close()

def test_user_creation_with_unique_email(db_session):
    service = UserService(db_session)
    user = service.create_user(email="alice@example.com", name="Alice")
    assert user.id is not None
    assert user.email == "alice@example.com"

    # Verify duplicate constraint
    with pytest.raises(ValueError, match="Email already registered"):
        service.create_user(email="alice@example.com", name="Alice Clone")
```

---

## 3. API & Contract Testing Playbook

### Core Principle
Assert that the HTTP/gRPC interface conforms strictly to the documented contract: schema shape, HTTP verbs, status codes, headers, and error formats.

### Verification Checklist
1. **Status Code Accuracy**:
   - `200 OK`: Successful read or update with response body.
   - `201 Created`: Successful creation (verify `Location` header).
   - `204 No Content`: Successful deletion or action with empty response.
   - `400 Bad Request`: Malformed JSON or syntax failure.
   - `401 Unauthorized`: Missing or invalid credentials.
   - `403 Forbidden`: Authenticated user lacks permission.
   - `404 Not Found`: Target resource identifier does not exist.
   - `422 Unprocessable`: Schema validation failure (returns field-level error messages).
2. **Schema Conformance**: Response payload matches JSON schema / Zod contract.
3. **Idempotency**: Consecutive `PUT` or `DELETE` requests produce identical state and status.

### Contract Test Example (Supertest / Express)
```typescript
import request from 'supertest';
import { app } from '../app';

describe('API Contract: /api/v1/orders', () => {
  it('POST /api/v1/orders returns 201 and Location header on valid payload', async () => {
    const res = await request(app)
      .post('/api/v1/orders')
      .set('Authorization', 'Bearer valid-test-token')
      .send({ itemId: 'item_123', quantity: 2 });

    expect(res.status).toBe(201);
    expect(res.headers).toHaveProperty('location');
    expect(res.body).toMatchObject({
      id: expect.stringMatching(/^ord_/),
      status: 'pending',
      quantity: 2,
    });
  });

  it('POST /api/v1/orders returns 422 with field-level details on invalid schema', async () => {
    const res = await request(app)
      .post('/api/v1/orders')
      .set('Authorization', 'Bearer valid-test-token')
      .send({ itemId: '', quantity: -5 });

    expect(res.status).toBe(422);
    expect(res.body.errors).toContainEqual(
      expect.objectContaining({ field: 'quantity', message: expect.any(String) })
    );
  });
});
```

---

## 4. System & End-to-End (E2E) Testing Playbook

### Core Principle
Validate user journeys through the rendered DOM in an actual browser environment using Playwright.

### Playwright E2E Flow
```typescript
import { test, expect } from '@playwright/test';

test.describe('E2E Checkout Flow', () => {
  test('User can browse products, add to cart, and complete order', async ({ page }) => {
    // 1. Visit catalog
    await page.goto('/products');
    await expect(page.locator('h1')).toHaveText('Product Catalog');

    // 2. Select product and add to cart
    const firstProduct = page.locator('[data-testid="product-card"]').first();
    await firstProduct.locator('button:has-text("Add to Cart")').click();

    // 3. Verify cart badge increments
    const cartBadge = page.locator('[data-testid="cart-badge"]');
    await expect(cartBadge).toHaveText('1');

    // 4. Open cart dialog & checkout
    await page.locator('[data-testid="cart-button"]').click();
    await expect(page.locator('[role="dialog"]')).toBeVisible();
    await page.locator('button:has-text("Proceed to Checkout")').click();

    // 5. Fill order details
    await page.fill('input[name="shippingAddress"]', '123 Test St');
    await page.click('button:has-text("Place Order")');

    // 6. Assert confirmation
    await expect(page.locator('[data-testid="order-confirmed"]')).toBeVisible();
    await expect(page).toHaveURL(/\/orders\/ord_/);
  });
});
```

---

## 5. Smoke & Sanity Testing Playbook

### Smoke Testing Checklist (Immediate Post-Deploy)
1. `GET /health` or `GET /status` returns HTTP `200` with status `"UP"`.
2. Core database connection active and responding within < 50ms.
3. Cache service (Redis) reachable.
4. Static assets and bundle chunks load without HTTP 404 or MIME errors.
5. Landing page renders with valid title and zero console exceptions.

### Sanity Testing Checklist (Post-Bugfix Validation)
1. Re-run reproduction test for the reported issue.
2. Verify direct upstream and downstream callers of the modified function.
3. Verify the fix did not inadvertently break the surrounding user flow.

---

## 6. Regression Testing Playbook

### The Red-Green Reproduction Invariant
When a bug is discovered or reported:
1. **Never edit implementation code first.**
2. Write a minimal test that asserts the correct behavior and fails on current code (RED).
3. Apply surgical patch to code.
4. Re-run test and verify it passes (GREEN).
5. Run full regression suite to ensure zero collateral regressions.

---

## 7. Acceptance & UAT Testing Playbook (BDD / Gherkin)

### Specification Format
```gherkin
Feature: Subscription Tier Upgrades

  Scenario: User upgrades from Free to Pro tier
    Given an authenticated user on the "Free" tier
    When the user selects the "Pro" plan at $29/month
    And provides valid payment confirmation
    Then the user account tier should immediately reflect "Pro"
    And a billing invoice receipt should be queued for email delivery
    And premium features should unlock without requiring a re-login
```

---

## 8. Cross-Browser & Compatibility Testing Playbook

### Browser Engine Matrix
Run Playwright across all 3 primary rendering engines:
- **Chromium**: Google Chrome, Microsoft Edge, Opera, Brave.
- **Gecko**: Mozilla Firefox.
- **WebKit**: Apple Safari.

### Responsive Breakpoint Verification
```typescript
test.describe('Responsive Layout Breakpoints', () => {
  const viewports = [
    { name: 'Mobile', width: 375, height: 667 },
    { name: 'Tablet', width: 768, height: 1024 },
    { name: 'Desktop', width: 1280, height: 800 },
  ];

  for (const vp of viewports) {
    test(`renders navigation properly on ${vp.name}`, async ({ page }) => {
      await page.setViewportSize({ width: vp.width, height: vp.height });
      await page.goto('/');

      if (vp.width < 768) {
        // Mobile hamburger menu must be visible, desktop nav hidden
        await expect(page.locator('[data-testid="mobile-menu-btn"]')).toBeVisible();
        await expect(page.locator('[data-testid="desktop-nav"]')).toBeHidden();
      } else {
        // Desktop nav must be visible, hamburger hidden
        await expect(page.locator('[data-testid="desktop-nav"]')).toBeVisible();
        await expect(page.locator('[data-testid="mobile-menu-btn"]')).toBeHidden();
      }
    });
  }
});
```
