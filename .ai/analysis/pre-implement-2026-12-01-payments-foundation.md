# Payments foundation review — 2026-12-01

**Initial verdict: no-go. Revised verdict: go for the design; implementation remains blocked on
E01 Phase 2 and the CLI’s E01 Phase 4/runtime dependency prerequisite.** All findings below are
corrected in the spec. This review neither implements payments nor closes a story criterion.

Spec: [payments foundation](../specs/2026-12-01-payments-foundation.md).
Reviewed against merged design commits for [E01](../specs/2026-11-27-accounts-and-access.md),
[S01](../specs/2026-12-01-mentor-invitations.md),
[S02](../specs/2026-12-01-mentor-profile.md),
[S03](../specs/2026-12-01-mentor-prices-and-slots.md),
[domain foundation](../specs/2026-12-01-domain-foundation.md),
[backlog](../specs/backlog.md), product brief, lessons, root/app AGENTS,
CODE_REVIEW.md and BACKWARD_COMPATIBILITY.md. Read live bodies/comments for
[#18](https://github.com/luxipux/ai_techleaders_project/issues/18),
[#20](https://github.com/luxipux/ai_techleaders_project/issues/20) and
[#22](https://github.com/luxipux/ai_techleaders_project/issues/22); no tracker changes.
An independent read-only agent reviewed cross-spec boundaries and re-reviewed the revision fence.
The user’s explicit instruction to apply fixes overrides the review skill’s analysis-only limit.

## Findings by severity — corrected

| ID | Severity | Evidence and consequence in the original spec | Applied fix and verification oracle |
|---|---|---|---|
| F01 | Critical readiness gate | Header declares `reviewed draft`; readiness R1 requires an implementation-ready status. R4 also fails where the claimed concurrency/recovery behavior is not supported by its contract. | Declare technical readiness after this review, with already approved Q1–Q7 and explicit implementation prerequisites. No new product approval is asserted. |
| F02 | High | Lifecycle `Why syncedAt` and edge table order observations by a DB timestamp taken before HTTP. A starts at t1 then pauses; B starts at t2, fetches X then pauses; Stripe moves to Y; A fetches/applies Y; B applies X with newer t2. A restricted account can become payable through the inverse ordering. A response-end timestamp is equally insufficient. | Replace the timestamp field with a global bigint revision fence: read before load, conditional increment in the event/effects transaction, conflict rolls back and answers 500 for re-fetch on retry. Never acknowledge the discarded snapshot. Step 6 uses controlled promises for both interleavings; step 5 tests conditional SQL with held pg transactions; #18 owes the complete handler/database oracle. |
| F03 | High | Consumer contract 5 allows Stripe writes only after a committed `changed` and forbids them on `unchanged`. Crash between commit and transfer leaves retries unable to complete payout. `subject + transition` keys also collide across lifecycle cycles. | #20/#22 must persist a recoverable operation intent, use a unique operation occurrence/idempotency key and test crashes before/after remote writes and ambiguous responses. Pending work can resume despite unchanged subject state. No transfer/refund/dispatcher implementation enters #18 or this foundation. |
| F04 | High | TLDR promises duplicate/stale requests cannot overwrite newer state, while `status === target` only detects immediate convergence. After `ready → restricted`, a delayed old `verify` is legal again. | Narrow lifecycle guarantees to legal atomic state changes/current-target no-op. Future consumers owe durable command identity or an expected revision and a delayed retry across a cycle. All remote refresh/backfill paths use the shared revision fence, not only webhooks. |
| F05 | High | Signed delivery Delta requires a timestamp “within 300 seconds”, but SDK tolerance alone checks age and permits future timestamps. String decoding also overclaims byte identity. | Feed original buffered bytes to the SDK; additionally validate the verified timestamp with an absolute 300-second window and reject ambiguous/malformed timestamps. Step 6 fixes time for ±300/±301 tests; step 7 tests chunked UTF-8/exact bytes; step 8 covers future signatures. Keep SDK verification, not hand-written HMAC. |
| F06 | High | Lock step restores `lock_timeout` in finally after 55P03. PostgreSQL has already aborted that transaction; restoration SQL throws 25P02 and can mask the retryable original error. | Restore on success; on statement failure propagate the original error and roll back before further SQL. SET LOCAL resets on rollback. Apply the same discipline to the fence; unit ordering asserts no restoration SQL after failure. |
| F07 | Medium | Mode check precedes source check, permitting an other-mode platform envelope at the Connect endpoint to receive the Connect acknowledgement. API row says “same” without documenting this exception. | Validate envelope/source first. Only actual other-mode Connect events get 200/no row; wrong-source envelopes always get 400. Platform mode mismatch remains 400, live keys remain startup errors until #20. Add combined wrong-source/other-mode test. |
| F08 | Medium | Replay enters at step 4 and does not validate retrieved identity/mode/source against the stored row. Audit-write failure after committed processing has no truthful outcome contract; refusals/retrieve failures are not clearly audited. | Validate retrieved immutable metadata before processing. Audit every syntactically valid replay attempt on a separate fork; refusals use failed/code. Audit failure exits 1 with `replay_audit_failed` and the already committed outcome, never a rollback claim. Step 9 covers mismatches, refusal, retrieve failure and audit failure. |
| F09 | Medium | Removing only the first stack line does not remove a multiline exception message. Raw error names and arbitrary AppError codes can also contain data. Failure recording omits complete CHECK-safe INSERT fields; “database down” assumes no uncertain commit. | Drop raw stack/name/message text; use fixed category and allowlisted codes/metadata. Specify complete failed INSERT/UPDATE and count once after rollback; never downgrade concurrent success. Lost commit acknowledgement returns 500 for dedupe/retry. Unit tests inject multiline text, arbitrary codes and commit uncertainty. |
| F10 | Medium | Phase 2 exit claims real-database fail/retry proof, while its empty production registry makes that flow impossible. Step 8’s “every Delta except handler failure” also cannot cover a handled revision conflict or startup configuration. | Enumerate foundation HTTP/ignored-event tests, unit config/replay/handler tests and SQL fence oracle separately. Preserve the product-owner-approved delegation of the first complete real-handler race/rollback tests to #18, with explicit barriers and row assertions. No production test handler or magic event id is introduced. |
| F11 | Medium | “Every lifecycle” and illustrative Connect states could be read as requiring changes to merged approval/retention logic. #18’s payout-negative criteria overlap #22, while S03 Q6/Q15 explicitly exclude Connect from D18. | Restrict the helper mandate to future consuming lifecycles. #18 owns onboarding/country/capability readiness; #22 proves actual payout suppression/execution. Preserve S01–S03 predicates/stamps/releases, domain monetary snapshots and #20 booking behavior. Changing a D18 predicate needs an explicit separate decision and preserves old stamps. |
| F12 | Low | Definition validation checks incoming edges, which permits disconnected cycles despite the plan promising unreachable-state rejection. History sorting by wall-clock time/random UUID cannot establish causal order. Post-retention “fix by hand” contradicts the single-writer rule. | Require graph reachability from initial; test disconnected cycles. Label history time informational. Consumers needing causal replay define a sequence. Post-retention repairs use reviewed reconciliation/lifecycle tooling; external manual compensation stays in R18. |

## Readiness, compatibility and remaining gates

R1–R6 pass for the revised design: ready status, no unanswered foundation decisions, defined
contracts, mapped local/consumer oracles, phase exit gates and verified actual source surfaces.
Merged specs are design authority, not implemented features: the entity registry is empty,
Cradle currently registers only ORM/EM/health, and core errors contain AppError/NotFoundError/
ValidationError. Clock, guarded routes and AuditLog remain E01 prerequisites. The spec defines
its own transactional scope shape rather than claiming E01 exports a named TransactionalScope.
There is no UI in this foundation; #18 supplies its UI design and readiness mapping.

Every phase was checked against all six BC surfaces:

| Phase | §1 exports/DI | §2 HTTP | §3 schema | §4 env | §5 CLI | §6 configs |
|---|---|---|---|---|---|---|
| 1 lifecycle | Add core lifecycle and db helper; scoped cradle addition | No route changes | New history table, migration/snapshot, append-only triggers | Unchanged | Unchanged | Add domain lint boundary; preserve existing configs |
| 2 webhooks | New scoped processor/reconciliation and client/config values | Two additive POST routes; health unchanged | Event table plus seeded bigint singleton; new migration/snapshot | Optional Stripe set; existing DB vars unchanged | Add payments:webhooks; existing scripts unchanged | Preserve sandbox, ORM CLI/runtime external packages and pipeline keys |
| 3 docs | Document shipped names | Document routes | Record contracts; no destructive migration | Document config | Document commands | Update BC/capabilities; no key changes |

No existing export/route is removed and no shared migration is edited. Reverting tables is safe
only before consumers; afterward roll back code only and use forward migrations. New schema
PRs retain the repository’s schema validation and risk policy.

Mitigated risks remain: global revision fencing can retry unrelated events at low volume;
network/lock budgets must fit the deployment timeout; #18 must prove the actual shared-EM
rollback/race path; #20 must reassess operational delays, remove the live-key guard deliberately
and satisfy domain Q11 before approval; #22 must design recoverable transfers and revalidate
capabilities. These are assigned consumer/release gates, not hidden work in #18.

## Validation

Docs-only changes: lint, typecheck, build and test:coverage passed (154 tests; 100% statements,
branches, functions and lines). git diff --check and relative document links checked. No runtime,
UI, route or database implementation changed, so integration was not run. The future tests
specified here are implementation obligations, not tests claimed to have run during this review.

Readiness: go
Report: .ai/analysis/pre-implement-2026-12-01-payments-foundation.md
Spec: .ai/specs/2026-12-01-payments-foundation.md

## Product-owner follow-up — 2026-12-01

A grilling session after this review surfaced product choices that the fixes implied. The
product owner approved the review changes and decided Q8–Q13 (spec, Resolved product
decisions): keep the global fence (#20 reassesses), #18 ships a reconcile CLI instead of manual
SQL, add a per-subject `seq` to `state_transition`, audit every replay attempt, retry a fence
conflict in-request up to 3 times, and record #18 obligations in the spec and backlog only. The
author also replaced the unbounded timeout note with a 10 s worst-case budget. Stripe documents
no fixed webhook timeout; late commits dedupe as `duplicate`. Readiness stays **go**, with the
same E01 prerequisites.
