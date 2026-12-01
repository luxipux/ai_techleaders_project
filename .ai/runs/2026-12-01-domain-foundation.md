# Domain foundation spec (Money and versioned operator settings; prerequisite of E02-S03 #17)

Goals:
- Write the `domain-foundation` spec owed by E01 (Q6a), scoped by the product owner to what E02-S03
  (#17) needs: a `Money` value type and versioned, audited operator settings (price bounds R21, fee R10)
- Record the split: the lifecycle helper and webhook idempotency go to a `payments-foundation` spec due before E02-S04
- Build on the E01, E02-S01 and E02-S02 specs; fresh-context review; validation; local commit (no push)

Spec: [2026-12-01-domain-foundation](../specs/2026-12-01-domain-foundation.md)
Status: in-progress

---

## 2026-12-01
- Covers: the domain-foundation spec, design-only (no code), written with om-spec-writing. The product owner answered Q1–Q6 with the recommended options: split (lifecycle helper and webhook idempotency go to a `payments-foundation` spec due before E02-S04), whole PLN in integer grosze, price = total the mentee pays, migration seed + `operator:settings` CLI, Q5 grandfathering, immediate effect.
- Decisions/pitfalls: a fresh-context review found 3 High / 11 Medium / 8 Low issues, all applied: shared-e2e-DB isolation, a deterministic race test, `change()` authorization (`operator.settings`) with an explicit `SettingsChanger` type, `AppError` subclasses for domain codes, a TRUNCATE trigger, `version` as PK, a lint guard for `app/src/domain`, a testable CLI `main`, and the corrected E01 phase gating (`tsx` lands in E01 Phase 4). Lesson added.
- Verified: lint, typecheck, test:coverage (154 tests, 100%) and build pass; docs-only change.
- Remaining: product-owner review and the design PR (pushing not authorized in this run); the owed `payments-foundation` spec; implementation (Phase 1 is unblocked, Phase 2 waits for E01).
