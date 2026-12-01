# Payments foundation spec (lifecycle helper + Stripe webhook idempotency; prerequisite of E02-S04 #18)

Goals:
- Write the `payments-foundation` spec owed by E01 Q6a and split out by domain-foundation Q1:
  a lifecycle (state-transition) helper and Stripe webhook idempotency, due before E02-S04 (#18)
- Build on the E01, E02-S01–S03 and domain-foundation specs; product-owner gate before drafting;
  fresh-context review; validation; local commit

Spec: [2026-12-01-payments-foundation](../specs/2026-12-01-payments-foundation.md)
Status: done

---

## 2026-12-01
- Covers: the payments-foundation spec, design-only, written with om-spec-writing. The product owner answered Q1–Q7 with the recommended options. One spec in two phases. A generic lifecycle helper with a forever, append-only `state_transition` table. Synchronous webhooks that rely on Stripe retries, plus the `payments:webhooks list|replay` CLI. CLI and logs for visibility. Metadata-only `stripe_event`. The `stripe` SDK in test mode only, until #20. Backlog prerequisite note linked.
- Decisions/pitfalls: a fresh-context review found 2 High (claim INSERT violated its own CHECK; re-fetch alone lets an older fetch overwrite a newer one), 5 Medium and 6 Low issues, all applied: `syncedAt` from the PostgreSQL clock with a `stale` result, two-statement `FOR UPDATE` locking, a saved and restored `lock_timeout` + `LockTimeoutError`, 200 for other-mode Connect events, redacted logs, failed-replay audit on its own fork, a byte-capped body reader, `list` without Stripe, and a concurrent-first-delivery e2e. Author's default, open to override: no cleanup job for `stripe_event`. Lesson added.
- Verified: lint, typecheck and test:coverage pass (154 tests, 100%); git diff --check clean. Docs-only, so no build or integration run is needed.
- Remaining: product-owner review of the draft and the design PR (push not done in this run); implementation waits for E01 Phase 2/4; #18 owes the first DB-level race and handler-failure integration tests.

## 2026-12-01 — Product-owner confirmation and branch push
- Covers: the product owner kept both open choices: no cleanup job for `stripe_event`, and #18 owns the first DB-level race and handler-failure integration tests. Both are recorded in Decisions in play. Branch pushed; no PR yet, at the product owner's request.
- Verified: docs-only wording change; git diff --check clean.
- Remaining: design PR when requested; implementation waits for E01 Phase 2/4.

## 2026-12-01 — Cross-spec review and corrections (local commit)
- Covers: requested review against merged E01/S01–S03/domain specs, backlog and live #18/#20/#22; initial no-go findings and revised design go recorded in the analysis report. Applied spec/backlog fixes, with independent cross-spec review and re-review.
- Decisions/pitfalls: timestamp ordering disproved; use a transactional bigint revision fence with rollback/500/refetch, narrow cycle-idempotency, retain recoverable external operations in #20/#22, correct signature/mode/replay/log/timeout contracts and earlier lesson advice.
- Verified: lint, typecheck, build and test:coverage pass (154 tests, all coverage metrics 100%); git diff --check and relative document links pass. Docs-only: no integration run or payment implementation.
- Remaining: design task complete; implementation still waits for E01 Phase 2 and CLI runtime prerequisites. #18 owes first actual-handler database race/rollback proofs; #20/#22 own payment/payout recovery. Local commit only; no push, tracker writes or changes to the unrelated settings edit.

## 2026-12-01 — Product-owner grilling after the second review, design PR
- Covers: the product owner approved the second review's changes and decided Q8–Q13. Global fence kept (#20 reassesses per-object). #18 ships a `payments:connect -- refresh` reconcile CLI instead of manual SQL. Per-subject `seq` added to `state_transition`. Every replay attempt audited forever. In-request fence retry helper (3 attempts). #18 obligations recorded in spec/backlog only. Author fix: 10 s worst-case budget (Stripe 3 s timeout with no SDK retries, 1 s lock waits for claim/fence/row, new attempt only before 4 s).
- Decisions/pitfalls: Stripe documents no fixed webhook timeout, so a late commit must stay safe (`duplicate`). The claim's row lock was missing from the first budget draft. Lesson added on review fixes that hide product choices.
- Verified: lint, typecheck and test:coverage pass (154 tests, 100% coverage); git diff --check clean. Docs-only, so no build or integration run.
- Remaining: design PR opened (Refs #18, #9); implementation waits for E01 Phase 2/4.
