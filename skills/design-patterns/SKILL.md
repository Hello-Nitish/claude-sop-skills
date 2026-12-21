---
name: design-patterns
description: Rust design patterns for RTK. Newtype, Builder, RAII, Trait Objects, State Machine. Applied to CLI filter modules. Use when designing new modules or refactoring existing ones.
triggers:
  - "design pattern"
  - "how to structure"
  - "best pattern for"
  - "refactor to pattern"
allowed-tools:
  - Read
  - Grep
  - Glob
effort: medium
tags: [rust, design-patterns, architecture, newtype, builder, rtk]
---

# RTK Rust Design Patterns

Patterns that apply to RTK's filter module architecture. Focused on CLI tool patterns, not web/service patterns.


## Map

| Section | Load |
|---|---|
| Pattern 1: Newtype (Type Safety) | [references/01-pattern-1-newtype-type-safety.md](references/01-pattern-1-newtype-type-safety.md) |
| Pattern 2: Builder (Complex Configuration) | [references/02-pattern-2-builder-complex-configuration.md](references/02-pattern-2-builder-complex-configuration.md) |
| Pattern 3: State Machine (Parser/Filter Flows) | [references/03-pattern-3-state-machine-parser-filter-fl.md](references/03-pattern-3-state-machine-parser-filter-fl.md) |
| Pattern 4: Trait Object (Command Dispatch) | [references/04-pattern-4-trait-object-command-dispatch.md](references/04-pattern-4-trait-object-command-dispatch.md) |
| Pattern 5: RAII (Resource Management) | [references/05-pattern-5-raii-resource-management.md](references/05-pattern-5-raii-resource-management.md) |
| Pattern 6: Strategy (Swappable Filter Logic) | [references/06-pattern-6-strategy-swappable-filter-logi.md](references/06-pattern-6-strategy-swappable-filter-logi.md) |
| Pattern 7: Extension Trait (Add Methods to External Types) | [references/07-pattern-7-extension-trait-add-methods-to.md](references/07-pattern-7-extension-trait-add-methods-to.md) |
| RTK Pattern Selection Guide | [references/08-rtk-pattern-selection-guide.md](references/08-rtk-pattern-selection-guide.md) |
| Anti-Patterns in RTK Context | [references/09-anti-patterns-in-rtk-context.md](references/09-anti-patterns-in-rtk-context.md) |
