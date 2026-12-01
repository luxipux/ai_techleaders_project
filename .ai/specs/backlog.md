# Backlogs

## .ai/specs/product-brief.md
Backlog source: .ai/specs/product-brief.md
Last filed: 2026-11-27

| Id | Issue | Title | Epic | Depends on | Adopted |
|---|---|---|---|---|---|
| E01 | [#8](https://github.com/luxipux/ai_techleaders_project/issues/8) | Accounts and access | — | — | no |
| E01-S01 | [#13](https://github.com/luxipux/ai_techleaders_project/issues/13) | A user signs in with GitHub or with email and password | #8 | — | no |
| E01-S02 | [#14](https://github.com/luxipux/ai_techleaders_project/issues/14) | A user sees only what their role allows | #8 | E01-S01 #13 | no |
| E02 | [#9](https://github.com/luxipux/ai_techleaders_project/issues/9) | Bookable mentors | — | — | no |
| E02-S01 | [#15](https://github.com/luxipux/ai_techleaders_project/issues/15) | The operator invites mentors in batches of 20 | #9 | E01-S02 #14 | no |
| E02-S02 | [#16](https://github.com/luxipux/ai_techleaders_project/issues/16) | An invited mentor publishes a profile with public work | #9 | E02-S01 #15 | no |
| E02-S03 | [#17](https://github.com/luxipux/ai_techleaders_project/issues/17) | A mentor sets prices and publishes slots | #9 | E02-S02 #16 | no |
| E02-S04 | [#18](https://github.com/luxipux/ai_techleaders_project/issues/18) | A mentor completes Stripe Connect onboarding | #9 | E02-S02 #16 | no |
| E02-S04-T01 | [#28](https://github.com/luxipux/ai_techleaders_project/issues/28) | Stripe Connect integration | #18 (story) | — | no |
| E03 | [#10](https://github.com/luxipux/ai_techleaders_project/issues/10) | Finding, booking and paying | — | — | no |
| E03-S01 | [#19](https://github.com/luxipux/ai_techleaders_project/issues/19) | A mentee finds a mentor by stack list or share link | #10 | E02-S03 #17 | no |
| E03-S02 | [#20](https://github.com/luxipux/ai_techleaders_project/issues/20) | A mentee books a slot and pays | #10 | E03-S01 #19, E02-S04 #18 | no |
| E03-S03 | [#21](https://github.com/luxipux/ai_techleaders_project/issues/21) | A mentee or mentor cancels a booking | #10 | E03-S02 #20 | no |
| E03-S04 | [#22](https://github.com/luxipux/ai_techleaders_project/issues/22) | The platform takes its fee and pays the mentor out | #10 | E03-S02 #20, E02-S04 #18 | no |
| E04 | [#11](https://github.com/luxipux/ai_techleaders_project/issues/11) | Text session and written output | — | — | no |
| E04-S01 | [#23](https://github.com/luxipux/ai_techleaders_project/issues/23) | A text session inside DevMentor with a written answer | #11 | E03-S02 #20 | no |
| E04-S02 | [#24](https://github.com/luxipux/ai_techleaders_project/issues/24) | The mentor drafts a note and the mentee approves or declines | #11 | E04-S01 #23 | no |
| E05 | [#12](https://github.com/luxipux/ai_techleaders_project/issues/12) | Operator support | — | — | no |
| E05-S01 | [#25](https://github.com/luxipux/ai_techleaders_project/issues/25) | The operator sets bounds and fee and logs manual actions | #12 | E01-S02 #14 | no |
| E05-S02 | [#26](https://github.com/luxipux/ai_techleaders_project/issues/26) | The operator resolves a quality dispute | #12 | E03-S02 #20 | no |
| E05-S03 | [#27](https://github.com/luxipux/ai_techleaders_project/issues/27) | The product records the time from booking to session start | #12 | E03-S02 #20 | no |
| E06 | [#29](https://github.com/luxipux/ai_techleaders_project/issues/29) | Later | — | — | no |

The tracker is the authority. The brief's earlier references to #19 and #25 do not match this tracker: no earlier mapping existed, and all ids above are new.

## Specification prerequisites (2026-12-01)

These supplement the filed story dependencies; they do not mark any issue adopted or completed.
E01 Q6a's original four-primitive follow-up was split by the product owner's domain-foundation Q1.

- [Domain foundation](2026-12-01-domain-foundation.md): Money and versioned bounds/fee before
  E02-S03 #17. Phase 1 is independent; Phase 2 needs E01 Phase 2, plus the E01 runtime CLI
  prerequisites for its CLI step (provided by Phase 4 or added as runtime dependencies).
- [Payments foundation](2026-12-01-payments-foundation.md): lifecycle helper (generic, forever
  `state_transition` history) and Stripe webhook idempotency before E02-S04 #18 and E03-S02 #20.
  Both phases need E01 Phase 2; its CLI step needs E01 Phase 4. It refuses live Stripe keys until
  #20's spec lifts the guard. No payment execution, concrete lifecycle or handler is delivered.
  Its revision fence guards overlapping remote observations; #18 owns the first real-handler
  database race/failure tests. #20/#22 own recoverable external operations and payout execution;
  Connect originally left S03’s D18 predicate/stamps unchanged; onboarding Q12 explicitly
  supersedes only the payout-blocked clause, preserving existing stamps and all other D18 rules.
  Post-review product-owner decisions (Q8–Q13): #18 also owes a `payments:connect -- refresh`
  reconcile CLI, a backfill of earlier ignored account events and friendly copy for exhausted
  fence retries. #20 reassesses per-object fencing and the hosting timeout before live mode.
- #20/#22 own immutable pre-Checkout monetary snapshots, payment outcomes and fee/payout tests;
  #25 consumes the settings service/CLI and retains its manual-action shared-note criterion.
  Domain foundation alone does not close #17/#20/#22/#25. Tracker bodies were not changed.
- [Mentor prices and slots](2026-12-01-mentor-prices-and-slots.md) (E02-S03 #17): needs E01
  Phase 4, S01, S02 and both domain-foundation phases. Owes #20: book through `isOfferable`,
  lock the slot, snapshot the price by slot duration. Owes #19: the `mentor_slot` source for
  "most recent published availability". Owns the D18 readout (published stamp, Q12 misses, verdict).
  D18 keeps latest-batch unused capacity outside invitation outcome totals. #17 AC4's
  publication/filter timing is delivered here; booking-time refusal is verified in #20.
  The three S03 implementation phases are internal checkpoints in one release, so recording
  is active before offers are usable in production.
  Batch 1 is sent only once E02-S02, E02-S03 and E03-S02 (#20) are live (S03 Q15); Connect (#18)
  completion is not part of that gate; #20’s existing dependency on #18 still requires
  its amended bookability implementation before batch 1.
- [Stripe Connect onboarding](2026-12-01-stripe-connect-onboarding.md) (E02-S04 #18, folds in
  #28): needs E01 Phase 2/4, S02, S03 and both payments-foundation phases. Express accounts,
  hosted onboarding, EEA + UK only; `ready` = transfers active, payouts enabled, nothing past due.
  Fulfils payments-foundation contract 7 (refresh CLI, `refresh --all` backfill, real-DB proofs).
  Amends S03: `unsupported`/`rejected` payout accounts make a mentor non-bookable (stamps kept).
  Owes #20: evaluate the full `isBookable` (incl. payout-blocked) at booking. Owes #22:
  `ConnectReadiness` plus the actual held/not-sent payout test (#18 AC2 moves into #22's
  acceptance criteria and #18 closes when its phases ship, Q23).
  #20’s existing #18 dependency ships the amended predicate before batch 1; onboarding completion
  is optional. Epic #9's "with Connect onboarding" outcome is tracker drift (not edited).
  Pre-live: DAC7/tax with the accountant next to domain-foundation Q11, and Stripe-confirmed
  cross-border/FX payout pricing for the PL platform (Q18). `full` service agreement for every
  country (Q17).
