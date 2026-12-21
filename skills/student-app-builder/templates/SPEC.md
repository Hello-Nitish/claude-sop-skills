# SPEC: <app name>

Version: 0.1   Based on: INTENT.md (<date>)   Status: draft | approved

## 1. Summary
<Three sentences.>

## 2. Scenarios
| ID | As a... | I want... | So that... |
|---|---|---|---|
| S-1 | | | |

## 3. Requirements
| ID | Requirement | Traces to (intent section / scenario) |
|---|---|---|
| R-1 | | |

## 4. Screens
For each screen: purpose, what is shown, actions, states (empty, loading, error).
### 4.1 <Screen>

## 5. Data model
| Entity | Fields | Stored where | Lifetime |
|---|---|---|---|

## 6. Agent design
- **Loop:** steps limit, what happens at the limit.
- **Tools:**
| Tool | Purpose | Inputs | Output | Risk | Confirmation |
|---|---|---|---|---|---|
- **System prompt:** <purpose, tone, rules; full text in /prompts>
- **Memory / context:** 
- **Failure behaviour:** model error, timeout, refusal, bad tool output.

## 7. Providers, keys and cost
Provider settings, where keys live, per-use cost cap.

## 8. Architecture
Stack (default: TypeScript + Bun + Tailwind + Neutralino/Capacitor), folders, any helper process and why.

## 9. Non-functional
Privacy, offline behaviour, performance targets, accessibility basics, logging (never log keys).

## 10. Risks and guardrails
| Risk | Guardrail |
|---|---|

## 11. Acceptance tests
| ID | Proves | Given | When | Then |
|---|---|---|---|---|
| T-1 | R-1 | | | |

## 12. Out of scope
(from INTENT.md non-goals)

## 13. Open questions (with proposed default)
- 
