# Mentor invitations spec (E02-S01: #15, epic #9)

Goals:
- Spec for E02-S01: the operator invites mentors in batches of 20; no mentor role without an
  invitation (R07/D08); each invitation asks for a bookable session within two weeks (R17/D18)
- Reuse the accounts-and-access (E01) primitives (`RoleService.grant`, `defineAction`/`definePage`,
  `AuditLog`, `Clock`, `hashToken`, `auth:cleanup`) instead of inventing new ones; respect D30

Spec: [2026-12-01-mentor-invitations](../specs/2026-12-01-mentor-invitations.md)
Status: in-progress

---

## 2026-12-01
- Covers: the spec, design-only (no code). Gate answers from the product owner: Q1a operator sends the link personally (no email channel, D30 untouched), Q2b email-bound links reusing E01's `github_email_mismatch`, Q3a stored batches of at most 20, Q4a D18 stop rule advisory, Q5a 14-day link expiry with "New link", Q6a publish-by deadline shown only.
- Decisions/pitfalls: E01 is approved but not implemented, so the spec lists E01 Phase 4 as a blocking dependency. An independent review led to: one implementation PR (a Phase-1-only release would send links that 404), a re-read of the latest batch after locking plus a partial unique index on open emails, row locks on revoke/reissue, `acceptedBy` set to null with name/email scrubbed (keeps D18 counts stable), and `invitation.created` kept forever. The owner kept the three additions beyond #15's ACs (`/mentor` deadline line, past-deadline count, `already_mentor`).
- Remaining: push and open the design PR; implement once E01 Phase 4 is merged; post the #32 constraints comment during implementation (plan step 8).

## 2026-12-01 — Codex review fixes
- Covers: review findings 1–4; anonymized invitation history, immutable 104-day PII cutoff, capped reissue expiry, complete action errors, existing-account email copy, and PostgreSQL verification requirements.
- Decisions/pitfalls: the product owner approved indefinite anonymized records and capacity freed only by revocation; reissue cannot extend retention. Recorded the lesson to preserve historical counters through cleanup.
- Verified: lint, typecheck, build and coverage passed (154 tests; 100% across all metrics); `git diff --check` passed. Database scenarios are specified for implementation, not implemented or run in this design-only change.
- Remaining: spec approval and E01 Phase 4 before implementation; no push authorized for this commit. Journal stays in-progress.

## 2026-12-01 — Grilling answers
- Covers: /grill-me with the product owner, answers Q1–Q9 applied to the spec. Q1/Q7 server-built masked email hint (`j•••@gmail.com`) in the three pre-accept hint states; Q2 D18 denominator = non-revoked invitations; Q3 no batch check date; Q4 explicit "Accept and publish a session by <date>" button; Q5 factual template; Q6 founders use the CLI, not batches; Q8 stored `acceptedAt` governs after a UTC-midnight rollover; Q9 batch 1 is not sent until E02-S02/S03 are live (operational rule plus a backend note).
- Decisions/pitfalls: Q9 was the main finding, since without it the publish-by clock would run before mentors can publish and D18 would measure the release schedule. Recorded as a lesson.
- Verified: lint, typecheck and build passed; test:coverage 154 tests, 100% on all metrics; `git diff --check` clean. Design-only; no code changed.
- Remaining: push and open the design PR (#15, epic #9); spec approval; implementation after E01 Phase 4. Journal stays in-progress.
