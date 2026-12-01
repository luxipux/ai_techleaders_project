# Domain foundation spec (Money and versioned operator settings; prerequisite of E02-S03 #17)

Goals:
- Write the `domain-foundation` spec owed by E01 (Q6a), scoped by the product owner to what E02-S03
  (#17) needs: a `Money` value type and versioned, audited operator settings (price bounds R21, fee R10)
- Record the split: the lifecycle helper and webhook idempotency go to a `payments-foundation` spec due before E02-S04
- Build on the E01, E02-S01 and E02-S02 specs; fresh-context review; validation; local commit (no push)

Spec: [2026-12-01-domain-foundation](../specs/2026-12-01-domain-foundation.md)
Status: done

---

## 2026-12-01
- Covers: the domain-foundation spec, design-only (no code), written with om-spec-writing. The product owner answered Q1–Q6 with the recommended options: split (lifecycle helper and webhook idempotency go to a `payments-foundation` spec due before E02-S04), whole PLN in integer grosze, price = total the mentee pays, migration seed + `operator:settings` CLI, Q5 grandfathering, immediate effect.
- Decisions/pitfalls: a fresh-context review found 3 High / 11 Medium / 8 Low issues, all applied: shared-e2e-DB isolation, a deterministic race test, `change()` authorization (`operator.settings`) with an explicit `SettingsChanger` type, `AppError` subclasses for domain codes, a TRUNCATE trigger, `version` as PK, a lint guard for `app/src/domain`, a testable CLI `main`, and the corrected E01 phase gating (`tsx` lands in E01 Phase 4). Lesson added.
- Verified: lint, typecheck, test:coverage (154 tests, 100%) and build pass; docs-only change.
- Remaining: product-owner review and the design PR (pushing not authorized in this run); the owed `payments-foundation` spec; implementation (Phase 1 is unblocked, Phase 2 waits for E01).

## 2026-12-01 — Review and local corrections
- Covers: review against E01 Q6a, backlog and GitHub #17/#20/#22/#25; initial no-go (1 Critical readiness, 4 High, 6 Medium, 2 Low), all 13 findings corrected in the spec and live cross-references; committed review report and lesson. Independent read-only schema/money review included.
- Decisions/pitfalls: exact integer money/parsing and snapshot observation points; same-EM audit atomicity and targeted post-rollback conflict mapping; full E01 Actor reuse; isolated settings E2E database; #25 manual note stays undelivered here; payments-foundation scope remains separate. No product decision changed.
- Verified: lint, typecheck, build and test:coverage pass (154 tests, 100% all four metrics); git diff --check and Node assertions for the spec arithmetic examples pass. Docs-only, so no integration/runtime behavior changed or integration test run.
- Remaining: this requested review/fix/local-commit task is complete; no push. Phase 1 is technically ready, Phase 2 awaits E01; implementation, design publication and payments-foundation are separate future work. Spec stays active, unimplemented.

## 2026-12-01 — Product-owner grilling (Q7–Q16) and design PR
- Covers: the product owner answered ten post-review questions, recorded as Q7–Q16 in the spec: whole-percent fees (0–99%, still `feeBasisPoints` with a `% 100` DB check), `set` preview + `Apply? [y/N]` with `--yes` and a non-TTY refusal (new read-only `preview()`), a ≥15-day notice rule for fee increases including promotion ends (P2B, counsel to confirm), `cli:<osUser>` kept, VAT owned by the product owner before the #20 spec, no cross-duration rule, manual compensation for mistaken snapshots. Report gained a decisions section; lesson added.
- Decisions/pitfalls: notice and compensation are operator processes owned by #25, not code; `preview` takes no lock, so `change()` still revalidates at commit.
- Verified: lint, typecheck and test:coverage pass (154 tests, 100%); git diff --check clean. Docs-only, so no build-dependent or integration behavior changed.
- Remaining: design PR review/merge (Refs #17, #9); payments-foundation spec; implementation (Phase 1 ready, Phase 2 waits for E01).
