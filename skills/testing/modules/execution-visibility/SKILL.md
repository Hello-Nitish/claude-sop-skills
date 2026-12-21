---
name: execution-visibility
description: Methodological frameworks for testing categorized by Execution Approach (Manual vs. Automated) and Internal Code Visibility (Black-Box vs. White-Box vs. Gray-Box).
---

# 👁️ Testing by Execution & Visibility

Testing can be systematically classified by **how tests are executed** (Execution Approach) and **how much of the application's internal code is visible** to the tester (Visibility / Design Techniques).

```mermaid
flowchart TD
    subgraph EXEC["1. BY EXECUTION APPROACH"]
        direction LR
        MAN["Manual Testing\nHuman-driven, exploratory, usability\n(Zero scripts, persona journeys)"]
        AUTO["Automated Testing\nScript-driven, CI/CD, repeatable\n(Vitest, Playwright, Pytest, Cargo)"]
    end

    subgraph VIS["2. BY CODE VISIBILITY"]
        direction LR
        BB["Black-Box Testing\nZero code awareness\n(Inputs & outputs, specifications)"]
        GB["Gray-Box Testing\nPartial architectural awareness\n(API testing + DB assertions)"]
        WB["White-Box Testing\nComplete code structure awareness\n(Paths, branches, statement coverage)"]
    end
```

---

## 1. By Execution Approach: Manual vs. Automated Testing

### Comparison & Selection Matrix

| Dimension | 🧑 Manual Testing | 🤖 Automated Testing |
| :--- | :--- | :--- |
| **Execution** | Human tester interacts with the live application | Pre-written scripts execute via CLI runners and CI/CD |
| **Best Suited For** | Exploratory testing, user experience (UX) evaluation, visual polish, ad-hoc checks | Repetitive regression suites, API contracts, high-volume stress tests, unit logic |
| **Speed & Repetition**| Slower; costly to repeat across multiple releases | Sub-second execution for unit tests; highly repeatable at zero incremental cost |
| **Flakiness Risk** | Subject to human fatigue and missed steps | Strictly deterministic if written without arbitrary sleeps |
| **Tooling** | Browser DevTools, screen recorders, issue trackers | Vitest, Jest, Playwright, Pytest, k6, GitHub Actions |

---

### Manual Testing Playbook & Heuristics
Manual testing is essential when subjective user experience, fluid design interactions, or exploratory curiosity are required.

#### A. Exploratory Testing (Session-Based Testing)
- **Timebox**: 30–45 minutes uninterrupted.
- **Charter**: e.g., *"Explore the onboarding flow as an enterprise user attempting to invite 50 team members"*.
- **Tactics**:
  - Deliberately try unusual navigation paths (browser Back/Forward buttons mid-transaction).
  - Rapid double-clicking on submit buttons to check for race conditions.
  - Paste multi-megabyte text into short form fields.

#### B. Usability & Persona Walkthrough
- Test from the perspective of non-technical users:
  - Is the visual hierarchy immediately obvious?
  - Do buttons clearly look clickable?
  - Are error messages helpful, or do they leak raw stack traces?

---

### Automated Testing Playbook
Automated testing handles repetitive, high-stakes verification where human error cannot be tolerated.

#### The Automation Pyramid
1. **Base (70% - Unit Tests)**: High speed, low cost, completely hermetic.
2. **Middle (20% - Integration & API Contract Tests)**: Verifies component interactions, DB queries, and API boundaries.
3. **Top (10% - End-to-End Browser Journeys)**: Critical user happy-paths automated via Playwright.

---

## 2. By Code Visibility: Black-Box, White-Box & Gray-Box Testing

### 1. Black-Box Testing (Specification-Based)

#### Concept
The tester views the software as an opaque "black box" with zero knowledge of its internal programming language, data structures, or code logic. Tests are derived strictly from external requirements, user stories, and specifications.

#### Core Black-Box Design Techniques
1. **Equivalence Class Partitioning**: Dividing the input domain into valid and invalid classes. Testing one representative value from each class.
2. **Boundary Value Analysis (BVA)**: Concentrating tests on the boundaries where defects cluster (`min - 1`, `min`, `max`, `max + 1`).
3. **Decision Table Testing**: Mapping complex multi-condition business rules (If User=Pro AND Balance>0 AND Region=EU -> Grant Access).
4. **State Transition Testing**: Validating transitions across entity states (e.g. Order: `Pending` -> `Paid` -> `Shipped` -> `Delivered`).

---

### 2. White-Box Testing (Structural / Glass-Box)

#### Concept
The tester (typically the software developer) has full visibility into the source code, architecture, and internal control flow. Tests are designed to exercise specific code statements, conditional branches, loops, and logic paths.

#### Core White-Box Metrics & Techniques
1. **Statement Coverage**: Percentage of executable source code lines exercised by tests.
2. **Branch / Decision Coverage**: Ensuring every `if/else` condition has been evaluated to both `true` and `false`.
3. **Path Coverage**: Testing all possible unique paths through a function from start to finish.
4. **Mutation Testing**: Automatically injecting small mutations/faults into the code (e.g. changing `>` to `>=`) to verify that existing unit tests fail ("kill the mutant").
5. **Data Flow Testing**: Tracking variable lifecycles (declaration -> assignment -> usage -> deallocation).

```typescript
// White-Box Branch Coverage Example
function processRefund(amount: number, isVip: boolean): boolean {
  if (amount <= 0) return false;          // Branch 1
  if (isVip || amount < 100) return true;  // Branch 2 & 3
  return false;                            // Branch 4
}
// White-box test suite MUST construct inputs covering all 4 branch paths.
```

---

### 3. Gray-Box Testing (Hybrid Architecture-Aware)

#### Concept
A powerful hybrid approach: the tester treats the user interface or API as a black box (focusing on end-user interactions), but leverages partial knowledge of internal database schemas, caching architectures, and server logs to construct deeper, more realistic tests.

#### Common Gray-Box Scenarios
1. **API Testing with Database Assertions**:
   - Send `POST /api/v1/orders` via HTTP.
   - Then directly query the PostgreSQL database to verify that inventory was decremented and an audit record was written to `order_events`.
2. **Cache Invalidation Testing**:
   - Update an entity via UI; inspect Redis key TTLs to verify the cache was invalidated.
3. **Log & Telemetry Verification**:
   - Trigger a simulated payment failure; inspect backend logs to verify that error codes are logged without leaking customer credit card data.
