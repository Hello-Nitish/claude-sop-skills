---
name: migration-system
description: >-
  Implement reversible, compatibility-safe system transitions: database schemas, data backfills,
  API version upgrades, protocol transitions, configuration restructures, and dependency migrations.
---

# 🔄 System & Data Migration — Safe Reversible Transitions

Map current readers, writers, data shape, compatibility window, and ownership before editing.

---

## 🛡️ Core Rules & Invariants

1. **Explicit Forward and Rollback Paths**:
   - Every change must have a tested, non-destructive forward path and a zero-loss rollback path documented upfront in Architecture Decision Records (ADRs).
2. **Expand ➔ Migrate ➔ Verify ➔ Contract (The 4-Phase Pipeline)**:
   - **Phase 1: Expand**: Add new fields, columns, endpoints, or data models alongside legacy ones without altering legacy behavior. Enable dual-writes where applicable.
   - **Phase 2: Migrate**: Backfill existing records idempotently in manageable batches. Ensure progress is observable and resumable.
   - **Phase 3: Verify**: Run comparative validations and automated assertions ensuring old and new paths produce bit-for-bit identical outputs.
   - **Phase 4: Contract**: Switch reads to the new schema/path. Deprecate and remove legacy artifacts **only after explicit human authorization**. Never contract implicitly.
3. **Preserve Existing Data**:
   - Destructive operations (dropping columns, truncating tables, renaming live keys) are strictly segregated into independent, manually approved steps.
4. **Mixed-Version Safety**:
   - Ensure systems remain fully functional during rolling deployments where multiple versions run concurrently.
5. **Idempotence & Observable Failure**:
   - Every migration step must be safely retryable without causing duplicate records or data corruption. Log progress and failures explicitly.
6. **Stop After Requested Stage**:
   - Stop immediately after the requested migration stage passes verification. Never perform later destructive contraction implicitly.
