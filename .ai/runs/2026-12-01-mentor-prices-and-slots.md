# Mentor prices and 25/50-minute slots spec (E02-S03 #17)

Goals:
- Write the E02-S03 (#17, epic #9) spec with om-spec-writing, on top of the E01, S01, S02 and domain-foundation specs
- Take over the S03 handoffs: foundation Consumer contract 1 and its Q12 (price relationship), S02's `isPublic`/unpublish effects, the D18 readout and threshold, combining Q12 misses without double-counting
- Ask the product owner the open product questions before drafting; fresh-context review; validation; local commit
- Review against merged E01/S01/S02/domain foundation, backlog and #17; correct design findings and commit locally without pushing

Spec: [2026-12-01-mentor-prices-and-slots](../specs/2026-12-01-mentor-prices-and-slots.md)
Status: in-progress

---

## 2026-12-01
- Covers: the E02-S03 spec, design-only, written with om-spec-writing. The product owner answered gate questions Q1–Q9 with the recommended options: one spec; 25/50 fixed per slot; one-off slots; Europe/Warsaw; 15-minute grid, ≥ 2 h and ≤ 56 Warsaw days ahead, no overlap, ≤ 40 open slots; bookable = isPublic + both prices + an offerable slot, no Connect; prepare early and hide on unpublish; no 25/50 price rule; a sticky `firstBookableAt` stamp with an advisory D18 verdict. Also a backlog prerequisite note and a lesson.
- Decisions/pitfalls: the stamp lives on the latest accepted invitation (it survives profile deletion), and the five D18 outcomes partition the non-revoked total (Q12 miss wins). A fresh-context review found 3 High / 5 Medium / 4 Low issues, all applied: flush before the SQL check, one `now` after the locks, grid-valid e2e fixtures, `withMentorLock` owning the transaction/retry, undecided only while the link is pending, the correct Frozen-by artifacts, the restored publish-by obligation, and the documented re-invitation edge.
- Verified: lint, typecheck, test:coverage (154 tests, 100%); git diff --check clean; Warsaw DST/weekday facts checked with Node Intl. Docs-only, so no build or integration run.
- Remaining: product-owner review of the draft and a design PR (not pushed in this run); implementation after E01 Phase 4, S01, S02 and the domain foundation.

## 2026-12-01 — Q10 and push
- Covers: the product owner accepted the re-invitation edge case as rare (recorded as Q10: only the latest accepted invitation is stamped). Branch pushed with no PR, per instruction.
- Verified: docs-only edit; git diff --check clean.
- Remaining: a design PR when requested; implementation after E01 Phase 4, S01, S02 and the domain foundation.

## 2026-12-01 — Cross-spec review and local corrections
- Covers: review against merged design PRs #30/#34/#35/#36 (local parity checked), backlog and live #17/#18/#20; severity-ranked report, corrected spec and backlog handoff, and indexed capacity/time-oracle lesson. Original NO-GO; revised GO for design after independent re-review.
- Decisions/pitfalls: preserve Q1–Q10, Q12 UTC-date precedence and sticky evidence; account for latest-batch unused capacity outside N, fix grid/DST/deletion/settings criteria, extract locks before writers and release all evidence hooks together. #18/#20 remain separate; no application code changed.
- Verified: lint, typecheck, test:coverage (154 tests, 100% all metrics), build in default and NODE_ENV=test; five Warsaw Intl oracles and both 25-minute DST ranges; git diff --check. Integration not run for this docs-only change. Sandbox wrapper failed before execution; approved commands ran successfully in /workspace.
- Remaining: upstream implementations and S03 implementation/production verification. Review task complete; this design journal remains in-progress until delivery. Local commit only; no push or tracker mutation.

## 2026-12-01 — Post-review product decisions (Q11–Q15) and design PR
- Covers: grilling after review 692c5fc. The product owner approved the review's product consequences as Q11 (latest-batch capacity C keeps the verdict Open), Q12 (verdict stays live/advisory), Q13 (delete an unbooked slot until it starts) and Q14 (one release), and added Q15: batch 1 waits for E03-S02 (#20) too; Connect is not part of the gate.
- Spec: decision table, TLDR, Dependencies release gate, S01 pre-batch note copy (also corrects "clock starts at acceptance" to D31's approval), Risks, step 11/12 and Decisions in play updated; backlog note; lesson on release gates matching the measured predicate.
- Verified: docs-only; git diff --check clean. Remaining: design PR review/merge; implementation after the upstream dependencies.
