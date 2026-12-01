# Mentor profile spec (E02-S02: #16, epic #9)

Goals:
- Spec for E02-S02: an invited mentor publishes a profile with a public-work link, beachhead stack
  tags and a plain description; publishing without a link is refused; no ratings (R04/N02, R16/D24)
- Build on E01 (accounts and access) and E02-S01 (mentor invitations) primitives; keep GDPR
  retention bounded; stay out of E02-S03 (prices/slots) and E03-S01 (list/share link)
- Record resolved product decisions and review against E02-S01, D31, backlog.md and #16;
  apply specification corrections, report go/no-go and commit locally without pushing

Spec: [2026-12-01-mentor-profile](../specs/2026-12-01-mentor-profile.md)
Status: done

---

## 2026-12-01
- Covers: the E02-S02 spec, design-only (no code), written autonomously with om-spec-writing. Defaults Q1–Q10 are logged in "Open Questions — Resolved assumptions"; Q1 (uuid URL), Q6 (no pre-publication review) and Q7 (90-day retention after role loss) are marked ⚠ for the product owner.
- Decisions/pitfalls: a fresh-eyes review found 2 High, 7 Medium and 6 Low issues. All were fixed: owner delete/unpublish moved to `account.self` (a former mentor could not erase their data), false "undo a mistaken revoke" claim removed, "more than 90 days" boundary pinned, URL validated on normalized `href`/`hostname`, metadata shares `findPublic`, AC3 test made concrete, the concurrency test mechanism stated, cleanup locks User rows, share-link/index surface trimmed. Lesson added.
- Verified: lint, typecheck, build and test:coverage passed (154 tests, 100%). Docs-only change.
- Remaining: product-owner review of the defaults, then push and open the design PR (not authorized in this run); implementation after E01 Phase 4. Status stays in-progress.

## 2026-12-01 — Product-owner answers Q1, Q6, Q7
- Covers: Q1 accepted (`/mentors/<uuid>`). Q6 overridden: the first publication of a profile needs founder approval via a new CLI `npm run mentor:profile -- pending | approve --id --version`; later edits, unpublish and re-publish do not; delete-and-recreate needs approval again. Operators preview awaiting profiles through a new `mentor.profile.review` permission. Q7 overridden: retention is 90 days from role revocation, using a cleanup-stamped `mentorRoleLostAt` that is cleared on re-grant.
- Decisions/pitfalls: `--version` (= `updatedAt`) stops a founder from approving content that changed after review; approval is bound to the row to close the delete-and-recreate bypass. The revocation stamp is taken by cleanup, not in E01's `RoleService.revoke` (E01 contract unchanged), so deletion is 90–91 days after the revoke, never earlier. Approval latency eats into S01's 14-day publish-by window: an operational daily `pending` run plus a note for E02-S03's D18 count. Lesson updated.
- Verified: lint passed after the edits (docs-only; typecheck/build/coverage unaffected and green in the previous commit).
- Remaining: confirm the Q2–Q5 and Q8–Q10 defaults; push and open the design PR when authorized; implementation after E01 Phase 4. Status stays in-progress.

## 2026-12-01 — Q2–Q5/Q8–Q10 accepted; publish window starts at approval
- Covers: the product owner accepted the remaining defaults and decided Q11: the two-week publish window starts at founder approval of the profile, not at acceptance. New decision record D31 partially supersedes R17/D18 (brief status columns updated, as with D30). The S02 spec now carries `Supersedes:` S01's publish-by sections, an "E02-S01 impact" table, a MODIFIED `mentor-invitations` requirement frozen by S01's tests, and a third phase that starts with characterization. S01 got only the one-line `Superseded by` annotation.
- Decisions/pitfalls: the start is stored once as `mentor_invitation.publishWindowStartedAt`, set at the first approval or at acceptance if the profile is already approved, and never reset, so delete-and-recreate can't extend it. Lock order invitation → User → profile matches S01/#32. This makes S01 a code dependency of S02. New gap Q12 (a mentor who never submits never starts the clock) defaulted to a visible "window not started" count, ⚠ for confirmation.
- Verified: lint passed after the edits (docs-only).
- Remaining: confirm Q12; push and open the design PR when authorized; implementation after E01 Phase 4 and S01. Status stays in-progress.

## 2026-12-01 — Q12 decided
- Covers: the product owner decided Q12: an accepted mentor without a started publish window 14 days after acceptance counts as not published for D18. Updated the Q12 row, data model (derived rule, no new column), S01 impact rows, the MODIFIED requirement with a new "No window 14 days after acceptance" scenario, edge cases, risks, migration note and step 8 tests; D31's decision point 3 and review trigger updated to match.
- Decisions/pitfalls: the miss is sticky (a later approval gives the mentor a deadline but doesn't undo the D18 miss) and is derived from `acceptedAt`/`publishWindowStartedAt` by UTC calendar date (start on D + 14 = miss). It applies whatever the cause, so an approval later than 14 days after acceptance also counts as a miss; the row shows "awaiting approval" so founders can qualify the readout.
- Verified: lint passed after the edits (docs-only).
- Remaining: no open questions. Push and open the design PR when authorized; implementation after E01 Phase 4 and S01. Status stays in-progress.

## 2026-12-01 — Source review, corrections and local commit
- Covers: severity-ranked pre-implementation report, corrected S02 contracts/Delta/test plan, traceability and GDPR release evidence; continued this journal and added/indexed a review lesson plus the existing retention lesson correction.
- Decisions/pitfalls: preserved PO Q1–Q12/D31, S01 history/capacity and S03 outcome ownership; fixed approval fingerprints/latest-invitation races, stale-save retention, missed revoke episodes, 92-day observation bound, creation-based audit expiry, former-owner discovery/redirects and invalid test fixtures.
- Verified: lint, typecheck, build and test:coverage passed (154 tests; statements/branches/functions/lines 100%); git diff --check passed. Documentation only; integration feature oracles are specified for implementation, not claimed executed.
- Remaining: local review/fix/commit scope complete; no push or tracker writes. Implementation remains no-go until E01 Phase 4/S01 and final spec approval; real-profile release requires recorded privacy/residual-identifier/backup-erasure evidence and S01's S02/S03 release gate.

## 2026-12-01 — Post-review grilling decisions; design PR
- Covers: product-owner decisions Q13–Q19 after the Codex review: approve refuses `owner_not_mentor` (new Delta scenario, contract, edge case, step 3 tests); audit-based revoke reconciliation accepted with keep + alert; 90–92-day retention wording; S03 owns the D18 readout; GDPR release gate blocks batch 1, tracked under #32; #16 AC1 refinement via a comment; `/account` controls kept. Analysis report gained a post-review note.
- Decisions/pitfalls: once a listing hides an item, the matching action must refuse it too, otherwise side effects (here a publish window) can start for an unreachable owner. `.claude/settings.json` (local plugin toggle) is deliberately not committed.
- Verified: lint (docs-only change).
- Remaining: design PR review/approval of the spec (R1); implementation after E01 Phase 4 and S01.
