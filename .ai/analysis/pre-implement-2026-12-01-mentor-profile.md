# Mentor-profile specification review — E02-S02 / #16

**Verdict before fixes: no-go.** Approval races, a collision-prone review token and a false
publication-failure count made the original specification unsafe to implement as written.
**Verdict after fixes: no-go for immediate implementation.** The technical findings below are
corrected, but the spec remains draft and E01 Phase 4/E02-S01 are not implemented. Real-profile
release additionally requires recorded GDPR/backup-erasure evidence. This review completes the
requested design corrections; it does not authorize implementation or claim GDPR compliance.

Spec: [mentor-profile](../specs/2026-12-01-mentor-profile.md). Reviewed 2026-12-01.
Original evidence: commit `d8a8608`, sections identified below; fixes are in this review commit.

## Findings by severity

| Id | Severity | Evidence and consequence in the original | Fix applied / verification oracle |
|---|---|---|---|
| C1 | Critical | Data Model, S01 impact, Delta “Deadline passes”: every elapsed window counted as “not published”; S03's publication evidence does not exist. A timely publisher would be called a failure, and overlapping Q12 misses could be counted twice. This fails readiness traceability R3 and crosses the S03 boundary. | Separate `deadlineElapsed` and sticky `noWindowMiss` flags/counts. S03 owns actual bookable-publication outcomes and threshold evaluation; preserve S01's non-revoked invitation denominator. Step 8 covers overlap and unchanged batch counts. |
| C2 | Critical | Service `approve`, Q6: version = millisecond `updatedAt`, but baseProperties uses `new Date()`. Changed content in the same millisecond can retain the version and be approved unseen, contradicting the approval contract (R4). | SHA-256 fingerprint over a specified canonical tuple of stored reviewable fields and profile id. Same helper in pending/preview/approve. Steps 3–4 cover equal-clock edits, identical content and malformed tokens. |
| H1 | High | `approve` chooses its invitation before User lock. Concurrent first acceptance or re-invitation can commit after that selection, leaving approval without a window. Only idempotent acceptance was tested. | Re-read latest accepted invitation under User lock; changed candidate rolls back and retries the full invitation → User → profile transaction, at most three attempts. Step 8 tests first acceptance, re-invitation, idempotency, exhaustion and rollback. |
| H2 | High | “Latest accepted invitation without a window” filters before choosing latest. An older unstamped row can be modified when the newest already has a window. | Choose latest overall first (`acceptedAt DESC, id DESC`), then stamp only if null; older rows never change. Step 8 includes older-null/newest-stamped regression. |
| H3 | High | Save deliberately succeeds after guard/revoke race and clears `mentorRoleLostAt`. A stale authorized request can postpone erasure and change a former mentor's retained profile. | Re-check mentor under User lock before writes; reject with forbidden without changing content or stamp. Ownership-only unpublish/delete remain available. Step 3 covers the blocked-save race. |
| H4 | High | Daily cleanup clears stamps only when it observes a re-grant. Re-grant and revoke between runs leave an old stamp, allowing deletion shortly after the new revoke. | Reconcile stamp against latest persisted mentor revocation under User/profile locks before deletion. Require target User/role audit metadata; add `data.role` compatibly if absent. Step 9 covers a new revoke after an 89-day stamp, operator-role exclusion and missing evidence. |
| H5 | High | Data Model calls invitation-window time “not personal data”, says audit data is empty despite `approved.data.invitationId`, and delegates remaining identifiers to #32 without a release gate. No lawful-basis or backup/restore-erasure requirement is given. | Classify linkable dates/ids/CLI labels as personal metadata, state the exact audit payload, retain approved Q8 periods without claiming anonymity, and require founders' recorded lawful-basis/privacy, residual-identifier and backup-expiry/restore evidence before real profiles. Steps 9–10 include the restore drill. |
| M1 | Medium | Q7 and Data Model promise 90–91 days after revoke despite observing revoke daily and deleting strictly after stamp + 90 days; an aligned daily schedule can take up to 92 days. Edge Cases also claims the profile is gone merely after 90 days. | State the actual observed-stamp policy, exact-90 keep boundary and up-to-92-day bound under ≤24-hour runs/no skips; alert on missed/skipped/overdue work. Step 9 pins both observation and deletion delays. Exact hard-cutoff retention would require a different approved policy. |
| M2 | Medium | Step 10 says audit ids remain “365 days after deletion”, contradicting E01's event-creation-based retention and Q8. | Retention expires strictly after each event's `createdAt + 365 days`; deletion does not restart old events. Step 9 tests old approval-event expiry and exact cutoff. |
| M3 | Medium | `pending` includes hidden profiles whose operator preview must return 404. Successful former-owner delete redirects to mentor-only `/mentor`. Owner preview is not discoverable after mentor navigation disappears. | Pending excludes owners without mentor; approval after a concurrent revoke still only approves content, per the accepted policy. `/account` offers own-profile preview/delete; former-owner actions return to `/account`, using server-derived targets. Step 6 tests discovery, redirects and metadata denial. |
| M4 | Medium | AC3 oracle scans all text except description, rejecting legitimate names such as “Star Reviewer” or work URLs containing “review”. | Assert absence of rating/review widgets/components and structured metadata; inspect fixed app copy separately from user fields. Four-tag labels remain exact. Step 6 includes the “Star Reviewer” fixture. |
| M5 | Medium | Deadline fixture backdates only the window, violating the new window ≥ acceptance check for a fresh acceptance. Phase 1 migration test applies only E01 while altering an S01 table. | Backdate acceptance consistently before window; run migrate/down/migrate with E01 and S01 applied. Steps 1 and 8 specify valid SQL fixtures. |
| M6 | Medium | Prior drift says only `/mentor` changes; Migration says S01 tables/scripts are untouched; Q10 says two phases while plan has three. S03 handoff dictates complete bookable formula/timestamp; Dependencies implies S02 directly unblocks #19 contrary to backlog. | Enumerate actual S01 changes, distinguish unchanged authorization from added acceptance stamp, use three internal checkpoints with exit gates, correct #19 dependency and leave S03's complete predicates/timing to S03. Add requirement-to-step-to-oracle table. |

C1/C2 are Critical because they fail mandatory readiness gates. Other High findings describe
serious correctness/privacy risks; all above are corrected in the revised design.

## Source reconciliation and scope

- **#16** was read live, including its sole comment. AC2 and AC3 are preserved. AC1 is refined by
  the product owner's recorded Q6 decision: save creates an owner preview; founder approval
  makes the first publication public. This is called out rather than silently rewriting #16.
  Neither the issue nor its comments were modified.
- **D31** is active and authorizes approval-based start, immutable invitation window and sticky
  no-window miss at acceptance date + 14. Those are retained; founder delay can still cause the
  Q12 miss. They are authorized scope, not accidental expansion into S03.
- **E02-S01** keeps token binding/expiry, capacity/history, acceptance permissions/idempotency,
  retention and its operational release gate. D31 supersedes the listed deadline/copy/readout
  sections. This commit edits S02's impact contract, not S01's historical design or D31.
- **backlog.md** keeps #16 → #15, #17 → #16 and #19 → #17. Prices, slots, payment prerequisites,
  publication evidence, bookable timing, list/filter/share/indexing and booking effects remain in
  their respective later stories. S02 reports elapsed clocks and the explicitly approved Q12
  miss, never infers bookable-publication failure from elapsed time.

## Readiness after corrections

| Gate | Result | Evidence / next action |
|---|---|---|
| R1 — declared status | Fail / Critical | Still draft. Existing approval of product decisions is not fabricated approval of this revised specification. Final spec approval remains before implementation. |
| R2 — blocking product questions | Pass | Q1–Q12 retain recorded PO answers. GDPR evidence is explicitly a real-profile release prerequisite, not silently asserted complete. |
| R3 — traceability | Pass | Added Requirement traceability; Delta and steps include boundary, overlap, rollback, episode and restore oracles. |
| R4 — contracts | Pass | Fingerprint shape, retry error, ownership/redirects, audit payload and readout flags are explicit. |
| R5 — phases | Pass with dependency gate | Three internal checkpoints with observable exits; no real-invitee activation before complete D31 changes and S03 release gate. |
| R6 — code grounding | Pass with dependency gate | `packages/app/src/server`, routes and `packages/db/src/entities` contain only foundation/health. E01/S01 primitives are identified as future dependencies, not current implementation. |

## Compatibility audit

All three phases were checked against every surface in BACKWARD_COMPATIBILITY.md:

| Protected surface | Phases 1–3 assessment |
|---|---|
| Workspace entry points and DI | Additive entity export/service registration; preserve current exports/constructors. New service remains request-scoped. |
| HTTP routes | Add `/mentor/profile`, `/mentors/[profileId]` and own-profile controls to E01's existing `/account`; existing public/health routes remain. UUID route stays an alias if later slugs arrive. |
| Database/migrations | Add mentor_profile plus nullable S01 window column/check, register entity and commit snapshot. Verify revert with E01/S01; never edit shared migrations; corrective forward migration after real data exists. |
| Environment | No env names/defaults changed. |
| Scripts/CLI | Add mentor:profile, keep existing names/flags/exits. Extend cleanup counts additively and characterize output first. Characterize optional `data.role` audit addition; do not change RoleService's profile-independent interface. |
| Configuration files | No schema/key/manifest change; runtime external packages, ORM CLI and sandbox launch remain. |
| Internal boundaries/coverage | Preserve app → db → core and frontend Tailwind; E2E stays black-box. Register Cradle/entities explicitly; retain 100% gate. |

No unbridged breaking change remains in the revised design. This commit changes documentation
only; migrations, routes, services and compatibility entries are future implementation work.

## Remaining gates and audit limits

1. Merge E01 Phase 4 and E02-S01, then reconcile their shipped contracts and approve this revised
   spec before implementation. Their absence is a known dependency, not grounds to invent code.
2. Before real profiles: founders record lawful-basis/privacy/retention approval, treatment of
   residual identifiers under #32, actual backup expiry and a restore-erasure drill. No arbitrary
   new legal basis or backup duration was selected by this review.
3. The existing S01 release gate still forbids batch 1 until S02 and S03 are live; temporary
   approval-only checkpoints must not start real-invitee windows.

Read the full target spec, S01 design and D31, backlog, brief decision/rule sections, relevant
E01 access/audit/retention contracts, lessons, repository review/compatibility rules and installed
Next connection/CDN guidance. An independent read-only reviewer checked races and lifecycle
rules and re-reviewed corrections. No `.uxproof` design contract exists. #16 was read via gh;
#17/#32 were treated as documented dependency/handoff references, not independently audited
issues. Missing D24/D18 source files noted in the spec are not invented. These are design
oracles, not executed feature tests: mentor/account/invitation code does not yet exist.

Validation results are recorded in the appended task journal entry. Integration tests are not
required for this documentation-only commit; no application/database/runtime code changed.

## Post-review product decisions (2026-12-01)

The product owner settled the remaining choices raised by this review (spec Q13–Q19): approval
now refuses owners without `mentor` (`owner_not_mentor`, superseding M3's "approval still
approves content"); H4's audit reconciliation is accepted with "missing evidence → keep + alert";
retention is stated as 90–92 days; S03 owns the D18 readout; the GDPR release gate blocks batch 1
and is tracked under #32; #16's AC1 refinement is recorded as a #16 comment; `/account` profile
controls are kept. R1 (spec approval) remains with the design PR review.
