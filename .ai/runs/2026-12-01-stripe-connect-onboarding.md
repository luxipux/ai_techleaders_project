# Stripe Connect onboarding spec (E02-S04 #18, folding in #28)

Goals:
- Write the E02-S04 spec with om-spec-writing: a mentor completes Stripe Connect onboarding and
  is marked ready for payout; unsupported countries are refused; #28 folded in
- Fulfil payments-foundation consumer contract 7 (refresh CLI, backfill, real-DB race/failure/fence tests, friendly copy)
- Product-owner Open Questions gate before drafting; fresh-context review; validation; commit

Spec: [2026-12-01-stripe-connect-onboarding](../specs/2026-12-01-stripe-connect-onboarding.md)
Status: done

---

## 2026-12-01
- Covers: the full E02-S04 spec, design-only, written with om-spec-writing. The product owner answered Q1–Q16: one spec with #28 as Phase 1; the platform collects and #22 transfers; Express accounts with hosted onboarding; EEA + UK only; onboarding not required to be bookable, but `unsupported`/`rejected` block bookability (S03 partially superseded, annotation added); Stripe asks the business type; DAC7/tax as a pre-live accountant gate; CLI-only founder tools; ready = transfers active + payouts enabled + nothing past due. Backlog note added (#20 owes the full `isBookable`, #22 reads `ConnectReadiness`).
- Decisions/pitfalls: a fresh-context review found 3 High, 7 Medium and 4 Low issues, all applied. Fixes: "verifying" mapped to `pending`, not `restricted`; write order around CHECKs (`choose_supported` before setting the country, `first_ready_at` before `verify`); country frozen by `create_requested_at`, with the metadata match limited to `not_created` rows; reset of `not_created` rows; `closed` rows skipped and deleted accounts treated as a no-op; justification and throttle for the side-effecting GET routes; Stripe-unconfigured predicate made consistent; S03 MODIFIED requirements restated in full; adoption budget; `details_submitted` stored; loopback-only fake Stripe base URL; 1 s lock discipline. Author default: `connect_account.*` audit kept forever. Lesson added.
- Verified: lint, typecheck and test:coverage pass (154 tests, 100% coverage); git diff --check clean. Docs-only, so no build or integration run.
- Remaining: implementation waits for E01 Phase 2/4, S02, S03 and the payments foundation. Branch pushed with no PR, at the product owner's request. Correct epic #9's outcome text when #18 is picked up.

## 2026-12-01 — cross-spec review and fixes
- Covers: severity-ranked review against merged E01/S01–S03/domain/payments designs, backlog and read-only #18/#28/#22/#20 requirements; corrected onboarding and narrow foundation/backlog annotations, added report and lesson. Original no-go becomes go for the revised design after prerequisites/phase gates; no feature implementation or tracker changes.
- Decisions/pitfalls: full agreements for cross-border Connect; fenced reset eligibility plus durable delete authorization; safe early-webhook attachment, actionable/ever-ready/missing mapping, User serialization for D18, distinct visibility/bookability, fixed-cutoff backfill and explicit #22 payout-hold handoff. No new payout execution or D18 gate; Stripe's non-atomic retrieve/delete limit remains explicit.
- Verified: lint, typecheck, build and coverage pass (154 tests, 100% all metrics); diff whitespace clean. Docs-only: new Stripe/DB/browser oracles are requirements for implementation, not tests claimed run here. Independent second reviews applied. Unrelated .claude/settings.json excluded.
- Remaining: E01/S02/S03/payments implementation and pinned SDK/platform smoke gate, then the implementation phases and #22 actual payout-hold proof. This review commit is local only; no push.

## 2026-12-01 — post-review product decisions (Q17–Q24)
- Covers: grilling after review 346a6df; product owner approved Q17–Q24. `full` agreement for every country (Stripe docs forbid cross-border payouts to `recipient` accounts). EEA + UK kept, with Stripe pricing confirmation as a pre-live gate. Pre-approved country narrowing before live. Ever-ready reset only for an account Stripe confirms missing. D18 unchanged. New `connect_adoption_needed` copy. #18 closes when its phases ship, with AC2 moved to #22. Audit retention `forever`.
- Decisions/pitfalls: the original Q5 fee rationale was unverified (Stripe PL pricing says cross-border "from 0.25%"); lesson added. The ever-ready missing path needs no reset intent or DELETE because a deleted Stripe account can't come back. Backlog note updated.
- Verified: lint, typecheck, test:coverage and build (see commit); docs-only, so no integration run.
- Remaining: same implementation prerequisites; the Q23 tracker comments happen when the phases ship. Design PR opened (Refs #18, #28, #9).
