# Mentor profile with public work (E02-S02)

Status: draft (2026-12-01; autonomous run with self-review fixes; product owner accepted Q1–Q5 and Q8–Q10, overrode Q6 (founder approval of the first publication) and Q7 (90 days from role revocation), and decided Q11 (publish window starts at approval, D31) and Q12 (no window 14 days after acceptance counts as not published); no open product questions remain; review corrections applied; post-review decisions Q13–Q19 recorded 2026-12-01; implementation blocked on E01/S01 and final spec approval; GDPR release evidence, tracked under #32, is required below)
Issues: #16 (E02-S02), epic #9 (E02)
Source: `.ai/specs/product-brief.md` (R04/N02, R16/D24, R13/D21, R07/D08, R17/D18, D30), `.ai/specs/backlog.md`
Extends: `.ai/specs/2026-11-27-accounts-and-access.md`
Supersedes: `.ai/specs/2026-12-01-mentor-invitations.md` — sections: publish-by start (Proposed Solution Q6a and grilling Q4/Q8; Delta requirement "Every invitation asks for a bookable session within two weeks"; UI copy for the ask, the accept button, the `/mentor` line and the batch summary; message template), per D31
Decision record: `.ai/specs/research/decisions/D31-publish-window-starts-at-approval.md` (active; partially supersedes R17/D18)

## 📝 TLDR

After E01/S01 are implemented, a mentor (someone who accepted an invitation, or a founder
granted `mentor` through E01’s CLI) will land on E01’s `/mentor` placeholder. Today the repository
has only the foundation and no accounts or mentor workspace. They cannot say who they are, and DevMentor
has no page a mentee could see. **Proposed (future behavior):** in `/mentor/profile` a mentor
enters a public display name, one link to their public work, one to four of the four beachhead
stack tags (TypeScript, React, Python, AI agents) and a plain description, then publishes. A
founder approves the first publication through a CLI; after that, edits go live immediately.
That approval also starts the mentor's two weeks to publish a bookable session (D31), which
changes E02-S01's "two weeks from acceptance" (see S01 impact). Their
page `/mentors/<id>` then shows exactly that, with no rating or review (N02/R04). Publishing
without a public-work link is refused. The mentor can unpublish or delete the profile at any time.
Prices, slots and "bookable" status stay in E02-S03.

## 📝 Open Questions — Resolved assumptions (autonomous defaults)

Written in an unattended run; each answer is what the design below uses. The product owner
decided all of them on 2026-12-01 (marked **PO**); none remain open. Q13–Q19 were decided after the
pre-implementation review (`.ai/analysis/pre-implement-2026-12-01-mentor-profile.md`).

| # | Question | Default chosen | Why | |
|---|---|---|---|---|
| Q1 | What URL does a mentor page have? | `/mentors/<profile uuid>`. No vanity slug in this story; E03-S01 (share link, R13) may add a slug as an **additional** alias. | A uuid route can gain an alias later without breaking sent links. A slug chosen now would fix rename, reserved-word and redirect rules before the share-link story designs them. | **PO 2026-12-01: default accepted.** |
| Q2 | Is a published profile public before the mentor is bookable (prices and slots arrive in E02-S03)? | Yes, at its URL, but **unlisted** (no list exists until E03-S01) and served with `robots: noindex`. The page says the mentor is not taking bookings yet. E03-S01 decides indexing and listing. | AC1 requires the page to show the profile. `noindex` keeps personal data out of search engines until the product actually offers sessions. S01's release gate means invitees reach this only once S03 is live. | **PO 2026-12-01: default accepted.** |
| Q3 | Which name does the page show? | A profile-specific `displayName` (1–100 characters), prefilled from E01's `User.name`. | E01 sets `User.name` once from GitHub (sometimes only the login) and offers no way to edit it. The mentor should publish only what they typed and saw (consent before publication). | **PO 2026-12-01: default accepted.** |
| Q4 | Which fields does a profile have? | Exactly: display name, **one** public-work URL (`https://` only), 1–4 stack tags from the fixed four, and a plain-text description of 1–1,000 characters. No photo, headline, employer, timezone, languages or extra links. | Matches R04 ("a link to public work and a plain description") and R16 with no uploads, no outbound fetches, and no extra personal data. A timezone belongs with slots (E02-S03). | **PO 2026-12-01: default accepted.** |
| Q5 | Drafts, or publish-on-save? | No drafts. One form submits **"Save and publish"**, which validates every field. A profile row exists only in a valid state. "Unpublish" hides it and keeps the data. "Delete profile" erases it. Unpublish and delete stay available to the owner after they lose the role (see API Contracts). | This is the smallest state model that satisfies AC2: a profile without a link cannot be published because it cannot be saved at all. Unpublish and delete give the mentor control over a public page with personal data. | **PO 2026-12-01: default accepted.** |
| Q6 | Do operators review a profile before it goes live? (The mentor-list note says invitations wait for "the first-profile check".) | **The first publication of a profile needs a founder's approval, given through a CLI; later edits, unpublish and re-publish do not.** A founder lists pending profiles (`npm run mentor:profile -- pending`), previews each on its page, and approves it (`npm run mentor:profile -- approve --id <id> --version <v>`). Approval belongs to the profile row, so delete-and-recreate needs a new approval. Takedown after approval stays E01's `npm run user:role -- revoke --role mentor`, logged in the shared operator note (R18). | The CLI matches E01's operator tooling (`user:role`) and needs no backend screen. The `--version` content-fingerprint check stops a founder from approving content that changed after they read it. Binding approval to the row closes the delete-and-recreate bypass. | **PO 2026-12-01: overridden** (autonomous default was no review). |
| Q7 | How long is a profile kept after its owner stops being a mentor? | **90 days counted from role revocation.** The page disappears immediately, because visibility requires the `mentor` role. Daily `auth:cleanup` stamps `mentorRoleLostAt` the first time it sees a profile whose owner holds no `mentor` role, clears the stamp if the role is back, and deletes the profile once the stamp is more than 90 days old. The owner can delete it themselves at any time, even without the role. A profile is deleted with its user (#32, FK cascade). | A re-grant within 90 days of the revoke restores the profile unchanged, whatever its last edit date. The stamp is taken by cleanup, not inside E01's `RoleService.revoke`, so E01's contract is unchanged. Cleanup reconciles each stamp with the latest mentor revocation audit event, so a re-grant and another revoke between runs starts a fresh retention episode. With runs no more than 24 hours apart, observing revocation and then waiting for a run strictly after stamp + 90 days can take up to 92 days from revocation; it never deletes earlier than 90 days. Missed or skipped runs delay erasure (E01 requires daily scheduling with failure alerts). | **PO 2026-12-01: overridden** (autonomous default counted from the last edit). |
| Q8 | What is audited? | `mentor_profile.published` (the mentor publishes or re-publishes), `.approved` (a founder, via the CLI), `.unpublished` and `.deleted`, with identifiers only (still personal data while linkable), kept 365 days from each event’s `createdAt`. Content edits to an already published profile are not audited, and cleanup deletions are counted but not audited, as in E01. | It answers "when did this mentor go live" for the founders' D18 readout without copying personal data into the log. | **PO 2026-12-01: default accepted.** |
| Q9 | Should this story pre-fill the public-work link from GitHub? | Yes, as a suggestion only: on the first visit the field is pre-filled with `https://github.com/<githubLogin>` from E01's `AuthIdentity`, and nothing is saved until the mentor submits. | "My GitHub is my profile" (mentor interview). Mentors always have GitHub (D30), so the suggestion is free and needs no network call. | **PO 2026-12-01: default accepted.** |
| Q10 | Split this story into the editor and the public page? | No. Neither ships value alone: AC1 needs both. One spec, one implementation PR with three phases. | Scope-cohesion check (skill rule). | **PO 2026-12-01: default accepted.** |
| Q11 | When do a mentor's two weeks to publish a bookable session start (E02-S01 says at acceptance)? | **At founder approval of the first publication of their profile (D31).** Recorded once as `publishWindowStartedAt` on the accepted invitation and never reset; if the profile is already approved when the mentor accepts (re-invitation), it starts at acceptance. | With approval in the path (Q6), a start at acceptance would spend the mentor's two weeks on founder latency and make D18 measure it. | **PO 2026-12-01: decided** (replaces the earlier "document the risk" approach); partially supersedes R17/D18 and E02-S01, see S01 impact. |
| Q12 | How do accepted mentors whose window never starts (no profile submitted, or never approved) count for D18? | **They count as not published once 14 days have passed since acceptance without a started window.** Derived from the stored dates, no new column: an accepted mentor is a D18 miss when `publishWindowStartedAt` is null and `acceptedAt + 14 days` has passed, or when its UTC start date is on or after acceptance date + 14 days (the calendar-date rule below). The count is sticky: a later approval gives the mentor their own deadline, but does not undo the D18 miss. `/backend/invitations` shows why (no profile, or awaiting approval). | Keeps every acceptor in D18's measurement. A mentor who does not engage within two weeks fails the check, as R17's original wording intended. | **PO 2026-12-01: decided** (overrode the default of showing them separately). |
| Q13 | May a founder approve a profile whose owner no longer holds `mentor`? | **No.** `approve` refuses with `ConflictError("owner_not_mentor")`, exit 1, and changes nothing. After a re-grant the founder approves again; the fingerprint is unchanged, so the same command works. | `pending` and the operator preview already hide such profiles, and approval would start a publish window (D18 deadline) for someone who cannot publish. Replaces Q6's earlier "approval of a revoked owner's content is allowed". | **PO 2026-12-01: decided** (post-review). |
| Q14 | How does cleanup detect a re-grant and second revoke between two runs? | Reconcile the stamp with the latest `role.revoked` audit event whose `data.role = "mentor"` (added additively to E01's role events if absent). Missing evidence → keep the profile, count an error and alert. | Keeps `RoleService` free of profile knowledge (Q7) while closing the early-deletion gap. Role events are kept forever, so evidence exists for every cohort created after the change. | **PO 2026-12-01: accepted** (post-review), including "missing evidence → keep + alert". |
| Q15 | What retention period is promised to mentors? | "Deleted 90–92 days after you stop being a mentor, or immediately when you delete it yourself." Never before 90 days; no work to hit exactly 90. | Daily observation of the revoke (Q7) gives up to 92 days with runs ≤ 24 hours apart. | **PO 2026-12-01: accepted** (post-review). |
| Q16 | Who reports D18 success or failure? | S02 shows three separate counts (deadline elapsed, D18 miss: no window within 14 days, window not started) and no failure total. E02-S03 (#17) owns bookable-publication evidence, combining it with Q12 misses without double-counting, and the D18 threshold. | Elapsed time is not evidence of non-publication; S03 owns that evidence. Batch 1 waits for S03 anyway (S01 release gate). | **PO 2026-12-01: accepted** (post-review). |
| Q17 | How binding is the GDPR release evidence? | A hard blocker for sending batch 1 (real profiles), **tracked under #32**, not a new issue. Building and testing with fixtures is not blocked. | Keeps all personal-data erasure work in one place. | **PO 2026-12-01: decided** (post-review). |
| Q18 | How is #16's AC1 reconciled with founder approval? | The issue body is unchanged; one comment on #16, posted with the design PR, records the Q6 refinement (save submits; approval makes the first publication public). | Reviewers checking against #16 see the approved refinement. | **PO 2026-12-01: accepted** (post-review). |
| Q19 | Where can an owner manage their profile after losing the role? | `/account` shows status, preview, Unpublish and confirmed Delete for anyone who owns a profile (current or former mentor). | A single "your data" place that always works; no new top-level navigation. | **PO 2026-12-01: accepted** (post-review). |

## 📝 Dependencies

- ⛔ **Blocked on E01 Phase 4 (Roles and areas)**, like E02-S01: `CurrentActor`, `permissions.ts`
  (`mentor.workspace`), `definePolicy`/`assertCan`, `defineAction`/`definePage`, `AuditLog` +
  `AUDIT_RETENTION`, `Clock`, `auth:cleanup`, the frontend form primitives, `/mentor`, and
  `AuthIdentity.githubLogin`. E01 is approved but not implemented (see Prior spec drift).
- ⛔ **Blocked on the E02-S01 implementation** (changed by Q11). Approval writes
  `publishWindowStartedAt` on S01's `mentor_invitation` and changes S01's publish-by copy and
  readout, so this story's implementation starts after S01's PR is merged. This matches the
  backlog edge (#16 depends on #15). Profile code itself still needs only the `mentor` role, so
  mentors granted through E01's CLI (no invitation) use the profile without a publish window.
- **E02-S01 release gate (its grilling Q9):** the founders send batch 1 only once E02-S02 and
  E02-S03 are live. This story is half of that gate; its GDPR evidence gate below additionally applies before
  real profiles are exposed. Approval time no
  longer reduces the mentor’s own window (Q11). Q12 still marks approval on or after acceptance
  date + 14 as a sticky D18 miss, including founder delay; the founders run
  `mentor:profile -- pending` regularly while a batch is open.
- **Unblocks E02-S03 (#17)**, which must treat "published profile" (below) as a precondition of
  "bookable". It contributes the profile prerequisite for E03-S01 (#19), which is blocked on E02-S03
  (#17), per backlog.md; that story reuses the visibility predicate and may add a share-link alias.
- `domain-foundation` (E01 follow-up) is not needed: no money, settings or lifecycle helper.

## 📝 Problem Statement

- **#16 acceptance criteria** (the AC1 refinement is recorded in a #16 comment, Q18):
  1. Given an invited mentor, when they save a profile with a public-work link, tags and
     description, then it shows on their mentor page. The design holds for any `mentor` holder;
     "invited" is how the role is obtained (S01), not a separate check. Founder approval is an explicit, PO-approved refinement of this criterion: saving submits
     the first profile; only approval makes it anonymous-public. Most tests use E01’s CLI grant;
     step 6's E2E adds one path through invitation acceptance (S01 is merged first).
  2. Given a profile with no public-work link, when they publish, then it is blocked (negative).
  3. Given any mentor page, then it shows no rating or review (N02) and only the four beachhead
     stack tags (R16).
- **Decisions:** R04/N02 (public-work link and plain description instead of ratings), R16/D24
  (four stack tags), R13/D21 (later list and share link need tags and a page), D30 (mentors are
  GitHub-verified). `decisions/D24-beachhead.md` is cited by the brief but missing from the
  repository (#33), so this spec cites the brief's R16/D24 rows.
- **Evidence:** the mentor interview rejected rating profiles ("my GitHub is my profile",
  `research/2026-08-22-interview-mentor.md`). The benchmarks (`research/2026-09-04-benchmark-*.md`)
  show star ratings and session counts as the norm that the interviewed mentor named as a reason
  not to join. 33 of the 50 prospects already have public work found
  (`research/2026-09-04-mentor-list-note.md`), so a required link is attainable for most of batch 1.

## 📝 Prior spec drift

- `.ai/specs/2026-11-27-accounts-and-access.md`, all sections: **not implemented.** The code has
  only `packages/app/src/server/{container,health}.ts`, `services/health-service.ts`, entity
  `base.ts` and a public `/backend`. This spec designs against E01 as specified. If E01 ships
  differently (for example `definePolicy`'s signature), the implementation follows the shipped
  E01 and records the drift in its journal.
- `.ai/specs/2026-12-01-mentor-invitations.md`: draft, not implemented. This spec changes its invitation window column, acceptance hook, ask/button/message copy,
  `/mentor` line and batch readout, as enumerated in E02-S01 impact. Those changes apply after
  S01 implementation; its other contracts remain intact.

## 📝 Proposed Solution

**A mentor-owned profile, published by the mentor, approved once by a founder, and visible only
while they are a mentor.**

- **Visibility predicate (one definition, reused later).** A profile is *public* when
  `publishedAt` is set, `approvedAt` is set, **and** its user currently holds `mentor`. It lives in one service method,
  so E03-S01's list and E02-S03's "bookable" check reuse it rather than re-deriving it. Revoking
  `mentor` (E01 CLI) hides the page on the next request with no profile write.
- **Save is publish (Q5).** `Save and publish` validates all fields, upserts the profile and sets
  `publishedAt` if it was null. Saving an already published profile updates it in place and keeps
  `publishedAt`. `Unpublish` clears `publishedAt`. `Delete profile` removes the row, so a later
  profile gets a new id and URL, needs approval again, and the old link stays dead.
- **First publication is approved (Q6).** Until a founder approves it, a published profile is
  *awaiting approval*: visible to its owner and to operators (preview), 404 to everyone else.
  `approvedAt` is set once and never cleared. Edits, unpublish and re-publish keep it, so approved
  mentors change their page without waiting. The approval CLI follows E01's `user:role` pattern
  (`tsx`, root env loader, `orm.em.fork()`, `closeOrm()` in `finally`, exit codes 0/1).
- **Publish window from approval (Q11, D31).** The first approval of a mentor's profile stamps
  `publishWindowStartedAt` on their latest accepted invitation, only if that invitation’s window has not started, in
  the approval transaction. Publish-by = that stamp + 14 days (calendar date, UTC, as in S01).
  S01's accept does the same when the accepting user's profile is already approved. The stamp is
  never moved, so delete-and-recreate or a later approval cannot extend the window.
- **Retention clock from revocation (Q7).** Cleanup stamps `mentorRoleLostAt` the first time it
  finds an owner without `mentor`, reconciles a new revoke since that stamp, clears it when
  the role is back, and deletes strictly more than 90 days after the reconciled stamp.
- **Ownership by actor, not by id.** The editor and its actions always load "the profile of
  `actor.userId`" and never take a profile id from the client, so there is no id to probe. The
  public page goes through a `mentorProfile` policy (`assertCan`), so a hidden profile and an
  unknown id both give 404 (E01's rule).
- **No outbound calls.** The public-work URL is validated syntactically and never fetched (no
  reachability check, no preview card), so there is no SSRF surface and no third-party dependency.

**Reused from E01; nothing parallel is introduced:**

| Need | E01 primitive |
|---|---|
| Mentor-only editor | existing permission `mentor.workspace` ("E02 pages extend it"); `definePage` / `defineAction` |
| Public page that hides non-visible profiles | `definePolicy` + `assertCan` (404), its second real consumer after `User` |
| Owner and operator preview on the public page | `CurrentActor.get()` resolved explicitly on a public page (E01's `/sign-in` pattern, also S01's `/invite`) |
| Operator review permission | new `mentor.profile.review` → operator in `permissions.ts` (E01: later specs add their permissions there) |
| Approval command | E01's CLI pattern (`user:role`): `tsx --conditions=react-server`, root env, forked EM, `AuditLog` with a `cli:<osUser>` actor |
| Audit + retention | `AuditLog.record`, four new `AuditAction`s in `AUDIT_RETENTION` |
| Time | `Clock` (`publishedAt`, cleanup cutoff) |
| Retention | `npm run auth:cleanup`, one more bounded rule |
| Forms | `ActionResult`; frontend `ActionForm` / `Field` / `SubmitButton` / `FormMessage` (Tailwind) |
| GitHub link suggestion | `AuthIdentity.githubLogin`, refreshed on every GitHub sign-in |

**Alternatives that lost:**
- *Derive the page from GitHub (name, bio, avatar) via the API:* needs a stored token or an
  unauthenticated, rate-limited fetch, publishes data the mentor did not type, and adds an
  external failure mode.
- *Draft and publish as separate states with partial drafts:* more states and tests for no
  acceptance criterion. Unpublish already covers "not ready to show".
- *Free-form tags:* R16 limits tags to the beachhead. A fixed enum with a database check makes AC3
  structural rather than a display filter.
- *A vanity slug now:* see Q1.
- *Approval in a backend screen (`/backend/profiles`):* more UI and tests for about 20 profiles
  per batch; the CLI plus the existing public page as a preview does the same job (Q6).
- *Approving every edit:* would delay corrections and keep approved mentors waiting; the product
  owner asked for first publication only.
- *Publish window = acceptance + 14 days + time spent awaiting approval:* it keeps a clock for
  mentors who never submit, but it is harder to explain to mentors and was not what the product
  owner chose. Q12's 14-days-from-acceptance rule covers the never-submitted case instead.
- *Computing the window from the profile's `approvedAt`:* deleting and recreating a profile
  would move it. Storing the start once on the invitation cannot be gamed.
- *Stamping the revocation time inside `RoleService.revoke`:* exact to the second, but E01's role
  service would have to know about profiles. A daily cleanup stamp is at most a day late (Q7).
- *Markdown description:* "plain description" (R04). Rendering plain text removes the XSS and
  link-spam surface of rich text.

**Market check.** ADPList, MentorCruise and Codementor centre their profiles on a photo, headline,
star rating, review count and session count. Topmate is a single-link page an expert shares with
their own audience (`research/2026-09-04-benchmark-*.md`). What they get right and this spec takes:
a stable per-mentor URL (Topmate) and skill tags as the filter axis (Codementor). What they carry
and this spec skips: ratings and counts (N02), photo upload and moderation, rich-text bios,
multiple link slots, and an availability calendar on the profile (E02-S03). Profiles without a
photo look sparser. That is accepted for 1.0 because the public-work link carries the trust
signal, as the interviewed mentor asked.

## 📝 Architecture

```mermaid
flowchart LR
  classDef new fill:#2f6feb,color:#fff,stroke:#1b4fb0
  classDef e01 fill:#e5e7eb,color:#111,stroke:#9ca3af
  classDef later fill:#fff,color:#111,stroke:#9ca3af,stroke-dasharray:4
  ws["/mentor\n(profile card)"]:::new
  edit["/mentor/profile\n(definePage, mentor.workspace)"]:::new
  acts["save / unpublish / delete\n(defineAction)"]:::new
  cli["npm run mentor:profile\npending / approve (operator CLI)"]:::new
  pub["/mentors/[profileId]\n(definePage, public)"]:::new
  svc["MentorProfileService (scoped)"]:::new
  pol["mentorProfile policy"]:::new
  audit["AuditLog"]:::e01
  cleanup["auth:cleanup"]:::e01
  s03["E02-S03 bookable / E03-S01 list"]:::later
  ws --> svc
  edit --> svc
  acts --> svc
  cli --> svc
  pub --> svc
  pub --> pol
  svc --> audit
  cleanup -.new rule.-> svc
  s03 -.reuse isPublic.-> svc
```

Takeaway: one new scoped service owns the profile and the visibility predicate. Access goes through
E01's permission, policy and guard primitives, and later stories consume the predicate instead of
duplicating it.

**New code:**

| Package | Code |
|---|---|
| `db` | entity `MentorProfile`; enum `StackTag`; migration `--name mentor-profile` + snapshot |
| `app/src/server/mentor-profile/` | `mentor-profile-service.ts`, `stack-tags.ts` (values + display labels), `profile-input.ts` (zod schema shared by action and tests), `profile-version.ts` (content fingerprint), constant `PROFILE_RETENTION_DAYS = 90` |
| `app/src/server/access/` | `policies/mentor-profile.ts`; `permissions.ts`: `mentor.profile.review` → operator; `audit-log.ts`: four actions + retention |
| `app/src/app/(frontend)/mentor/` | `page.tsx` (profile card replaces E01's placeholder copy); `profile/page.tsx`, `profile/actions.ts`, `profile/_components/` |
| `app/src/app/(frontend)/account/` | own-profile status, preview link, unpublish and confirmed delete controls |
| `app/src/app/(frontend)/mentors/[profileId]/` | `page.tsx` (public, `generateMetadata` with `robots: { index: false }`) |
| `app/src/cli/auth-cleanup.ts` | one more retention rule (stamp, clear, delete) |
| `app/src/cli/mentor-profile.ts` + `package.json` script `mentor:profile` | `pending` and `approve --id <uuid> --version <sha256>` |

The existing `/account` page gains an own-profile link and delete control, available after role
loss; it introduces no new top-level navigation item. No new dependencies, env vars or Route Handlers. One new permission
(`mentor.profile.review`) and one new npm script (`mentor:profile`). "Mentor workspace" already
links to `/mentor`.

**MentorProfileService** (scoped; `Pick<Cradle, "em" | "clock" | "auditLog">`). Each mutating
method owns one short explicit transaction on the request `em` (E01 transaction boundary). It
first locks the actor's `User` row (`FOR UPDATE`), the same row E01's `RoleService` and the #32
deletion lock, so concurrent saves, unpublish/delete and role changes serialize. The global lock
order is invitation → User → profile: `approve` and S01's changed accept take all three in that
order, every other path takes a suffix of it, and none takes them in reverse.

- `getOwn(actor)`: the actor's profile or `null`, plus a `suggestedPublicWorkUrl` from
  `githubLogin` when no profile exists.
- `save(actor, input)`: validated input (below). Lock User and re-check `mentor` before writing
  (missing → `ForbiddenError("forbidden")`, with no writes). Then insert/update the actor's
  profile, set `publishedAt = clock.now()` when null, clear `mentorRoleLostAt`, and audit
  `mentor_profile.published` on the null → set transition only. Returns
  `{ profileId, status }` (`awaiting_approval` or `public`).
- `listPending()` (CLI): profiles with `publishedAt` set, `approvedAt` null and a current mentor owner, oldest
  first (`publishedAt`, then id), with owner email, `publishedAt`, `version` and preview URL.
  Hidden profiles are excluded because the operator cannot preview them.
  `version` is SHA-256 hex of UTF-8 `JSON.stringify([profile.id, displayName, publicWorkUrl,
  stackTags, description, publishedAt.toISOString()])` from the normalized stored values.
  The same helper supplies pending, preview and approval; it is not persisted or audited.
  `updatedAt` remains a timestamp, never an approval token: same-millisecond edits must change
  the fingerprint when reviewable content changes.
- `approve(by, profileId, version)` (CLI; `by = { kind: "cli", osUser }`): discover the owner,
  select their latest accepted invitation **before** filtering on window state (order by
  `acceptedAt DESC, id DESC`), lock that invitation if present, then lock User, then profile.
  Re-read the latest accepted invitation under the User lock. If its id differs from the selected
  id (including no invitation → first acceptance), roll back and retry the whole transaction;
  never acquire a newly discovered invitation lock while holding User. At most three attempts;
  exhaustion → `ConflictError("profile_busy")`, exit 1, ask the founder to retry. This handles
  first acceptance and re-invitation as well as idempotent acceptance without reverse locks.
  Unknown/deleted id → `NotFoundError`. Unpublished or already approved →
  `ConflictError("not_awaiting_approval")`. Owner without `mentor` (re-read under the User lock)
  → `ConflictError("owner_not_mentor")` with no writes (Q13). Recomputed content fingerprint ≠ `version` →
  `ConflictError("profile_changed")` ("The profile changed after you reviewed it. Review it again.").
  Otherwise set `approvedAt = clock.now()`; stamp only the selected latest invitation when its
  window is null, using that same time, and never stamp an older invitation. Audit
  `mentor_profile.approved` with `{ invitationId }` only when a window started. One transaction:
  failure leaves neither stamp. A revoke committed before approval takes the User lock makes
  approval fail with `owner_not_mentor` (Q13); a revoke committed after it hides the approved
  page on the next request. Hidden profiles are not discoverable through pending or operator
  preview, and cannot be approved.
- `unpublish(actor)`: lock User. No profile or already unpublished → success, no audit
  (idempotent). Otherwise set `publishedAt = null` and audit `.unpublished`.
- `delete(actor)`: lock User. No profile → success, no audit. Otherwise delete the row and audit
  `.deleted` (subject = the deleted profile id).
- `findPublic(profileId, actor)`: load the profile joined with the owner's `mentor` role, then
  `assertCan(mentorProfilePolicy, actor, "read", profile)`. Returns the display fields and a
  `preview` value: `null` (public), `{ as: "owner", reason }` or `{ as: "operator", approveCommand }`.
- `isPublic(profile)`: `publishedAt != null && approvedAt != null && ownerHasMentorRole`. Only this single-profile form
  ships. E03-S01 adds the list (SQL) form next to it, with a test that both forms agree.

The guard checks `mentor.workspace` before the handler runs, and save re-checks the role under
the User lock. A revoke committed first therefore rejects the save without changing profile
content or its retention stamp. Unpublish/delete remain ownership-only, even after revocation.

**`mentorProfile` policy:** `read` is allowed when `isPublic`; when the actor owns the profile
(owner preview: unpublished, awaiting approval, or after losing the role); or when the actor has
`mentor.profile.review` and the profile is awaiting approval **and its owner still holds mentor** (operator preview for the review). There are no other actions:
mutations are keyed by `actor.userId` and never by a resource id. `save` needs `mentor.workspace`.
`unpublish` and `delete` need only `account.self` (every signed-in user), so a former mentor can
still erase their own hidden profile (GDPR); for a user without a profile they are no-ops.
Operators get no other extra read: unpublished and hidden profiles stay private to their owner.

**Input validation (`profile-input.ts`, zod; same schema in the action and the unit tests):**

| Field | Rule | Error message (field error) |
|---|---|---|
| `displayName` | trim; 1–100 characters counted as code points (`[...s].length`, matching PostgreSQL `char_length`); no control (Cc) or format (Cf) characters, so no bidi overrides or zero-width-only names | "Enter the name to show on your page (up to 100 characters)." |
| `publicWorkUrl` | trim; required; WHATWG `URL` parse (the scheme is matched case-insensitively and normalized to lower case); protocol `https:`; checked on the parsed `url.hostname`: a dotted DNS name, not an IP literal in any form WHATWG normalizes to one (`https://2130706433`, `https://0x7f.1`, `https://[::1]`), not `localhost` and not a single label; no username/password; stored as `url.href`, and the ≤ 2,048-character limit is checked on that normalized value (IDN hosts grow as punycode) | missing: "Add a link to your public work — publishing needs one." invalid: "Use a full https:// link, for example https://github.com/you." |
| `stackTags` | `formData.getAll`; each value in `typescript \| react \| python \| ai-agents`; deduplicated; 1–4; stored in that canonical order | "Choose at least one stack." / unknown value: "Choose from TypeScript, React, Python or AI agents." |
| `description` | normalize `\r\n` → `\n`; trim; 1–1,000 code points; no Cc characters except `\n` and `\t`; no bidi control characters (U+202A–U+202E, U+2066–U+2069) | "Describe what you have done (up to 1,000 characters)." |

## 📝 Data Model

| Entity (table) | Fields | Constraints / notes |
|---|---|---|
| `MentorProfile` (`mentor_profile`) | `...baseProperties`, `user` → User, `displayName` text, `publicWorkUrl` text, `stackTags` `text[] not null` (values from `StackTag`; not a native PostgreSQL enum, so the `<@` check type-checks), `description` text, `publishedAt` datetime?, `approvedAt` datetime?, `mentorRoleLostAt` datetime? | unique `user`; FK `user` **on delete cascade**. Checks: `char_length(display_name)` 1–100; `char_length(public_work_url)` ≤ 2048 and `public_work_url like 'https://%'`; `cardinality(stack_tags)` 1–4 and `stack_tags <@ array['typescript','react','python','ai-agents']`; `char_length(description)` 1–1000. No extra index: about 100 rows in 1.0. No database check ties `approvedAt` to `publishedAt`: an approved profile may be unpublished later. The approver is in the audit log, not on the row. |

- `StackTag` is a TypeScript union with display labels in `stack-tags.ts`. Changing the set needs
  a superseding R16 record, a migration replacing the check, and a decision on existing rows. That
  path is deliberately hard (AC3).
- Status is derived, in this order: no row → *not created*; owner not mentor → *hidden* ("Hidden:
  you no longer hold the mentor role"); `publishedAt` null → *unpublished*; `approvedAt` null →
  *awaiting approval*; otherwise *public*.
- No GIN index on `stackTags` yet. E03-S01 adds whatever its list query needs.
- **Sensitive data and retention.** Every field is personal data that the mentor chose to publish.
  - Erasure on request: the owner deletes the profile (immediate live-database hard delete), also after losing
    the role, from `/account` or the owner preview. `/account` provides the discoverable route
    even when the owner no longer has the mentor menu or has lost the profile URL. A user deletion
    (#32) cascades.
  - Retention after leaving the role (Q7, 90 days from revocation). Each `auth:cleanup` run:
    1. **reconciles/stamps** `mentorRoleLostAt = now` for an owner without `mentor` when the
       stamp is null **or** their latest mentor `role.revoked.createdAt` is later than the stamp.
       This detects a re-grant and second revoke between runs; operator-role events do not count;
    2. **clears** the stamp when the owner holds `mentor` again;
    3. **deletes** only when the reconciled stamp is **more than** 90 × 24 hours old (exactly
       90 days is kept) and the owner still lacks `mentor`.

    Every step first locks User (`FOR UPDATE SKIP LOCKED`), then profile, re-reads the role and
    latest mentor revocation, and reconciles before deleting. Never delete using a stale stamp.
    Re-grants committed while cleanup waits are preserved; skipped rows retry on the next run.
    E01's audit lookup must identify the target User and `data.role = "mentor"`. Characterize
    that payload before implementation; if the shipped E01 does not include `data.role`, add this
    enum field additively to `role.granted`/`role.revoked` emission in S02 and test it. Do not add
    profile-specific writes or dependencies to `RoleService`. A missing revocation event is an
    operational error: keep the row, report an error count and alert rather than invent a cutoff.

    Each step processes at most E01's 10 × 1,000 rows per run, reports counts only, and running it
    again is safe. Because the stamp is taken at the first daily run after the revoke, deletion
    is never before revocation + 90 days and may take up to revocation + 92 days with runs at
    most 24 hours apart and no skips. This is the daily-observation implementation of Q7, not an
    exact 90-day hard cutoff. Missed/skipped runs or batch backlog delay it and require alerts for
    oldest overdue row and cleanup failures; they do not extend the policy. A role lost and
    regained between two runs is never stamped unless it is lost again; the latest revoke then
    governs a new episode. An unpublished profile of a
    current mentor is kept while they remain a mentor. It is theirs to edit or delete.
  - Audit `data` is absent for published/unpublished/deleted and is absent or `{ invitationId }`
    for approved. `subjectId`, `actorUserId`, CLI labels and invitation ids are linkable personal
    data, retained for operator accountability under Q8 for 365 days from each event's `createdAt`,
    not from profile deletion. Nothing from profile text reaches logs or audit. E01's `forever`
    role history and S01's audit links can still identify someone after row anonymization; this
    story does not claim they are anonymous or silently change those retention decisions.
  - `approvedAt` and `mentorRoleLostAt` are timestamps about the mentor and are erased with the row.
  - **GDPR release gate (founders accountable):** before exposing real profiles, document in the
    privacy notice the lawful basis and purpose for public profile processing, voluntary submission,
    unpublish versus live-data deletion, the observed role-loss period, Q8's audit period and the
    residual invitation/role history. Publication acknowledgement is not blanket GDPR consent to
    indefinite audit retention. Record the approved treatment of residual identifiers with #32,
    including response to erasure requests; no completed legal assessment is claimed here.
    Store evidence in `.ai/analysis/mentor-profile-release-evidence.md`, linking the published
    privacy notice, the approved #32 treatment and the deployment/run record; do not expose PII.
    Record the actual backup retention/expiry and restore procedure before release: restrict backup
    access, preserve erasure records outside restored snapshots, and replay deletions before a
    restored service serves traffic. A restore drill must prove deleted profiles do not reappear.
    Do not invent an unapproved backup period or promise deletion from backups on the same day.
    The gate is tracked under #32 (Q17) and blocks sending batch 1; fixture-based development
    and testing are not blocked. The notice states retention as "deleted 90–92 days after you
    stop being a mentor, or immediately when you delete it yourself" (Q15).
  - The page is `noindex`. Copies made outside DevMentor (link previews, screenshots, archives)
    cannot be recalled. The editor says so next to "Save and publish".

```mermaid
flowchart LR
    classDef newEntity fill:#2f6feb,color:#fff,stroke:#1b4fb0
    classDef existingEntity fill:#e5e7eb,color:#111,stroke:#9ca3af
    entity_1["MentorProfile"]:::newEntity
    entity_2["User (E01)"]:::existingEntity
    entity_3["UserRole (E01)"]:::existingEntity
    entity_4["AuthIdentity (E01)"]:::existingEntity
    entity_5["AuditEvent (E01)"]:::existingEntity
    entity_6["MentorInvitation (S01, + publishWindowStartedAt)"]:::existingEntity
    entity_2 -->|"1-0..1 (cascade)"| entity_1
    entity_2 -->|1-n| entity_3
    entity_2 -->|1-n| entity_4
    entity_1 -.->|"1-n (soft, subjectId)"| entity_5
    entity_2 -->|"1-n (acceptedBy)"| entity_6
```

**Change to S01's `MentorInvitation` (Q11):** add `publishWindowStartedAt` datetime?, with a check
that it is null unless `acceptedAt` is set and not earlier than `acceptedAt`. This is personal
metadata while linkable through the invitation, its owner or retained audit events. It follows
S01's existing row retention; clearing invitation PII is not proof that all audit links are anonymous.
Publish-by is derived: `publishWindowStartedAt + 14 days`, or "not started". The D18 miss (Q12)
is derived too. With D = the acceptance date (UTC), an acceptor is a miss when the window is null
and today (UTC) ≥ D + 14, or when the window's start date (UTC) ≥ D + 14. Calendar dates, as in S01;
the Q12 row's wording refers to this rule. Approval at 00:00 UTC on D + 14 is a miss; approval
at 23:59 UTC on D + 13 is in time. The mentor's own publish-by timestamp is start + 14 × 24 hours,
shown as its UTC date. `deadlineElapsed` means `now >= publishBy`; it reports elapsed time only.
Q12's sticky `noWindowMiss` and `deadlineElapsed` are separate flags/counters, not added as a
failure count. S03 supplies actual bookable-publication evidence and its timing oracle.
Use `COUNT(DISTINCT invitation.id)` if S03 later combines flags; never double-count overlaps.
S01's total-issued/non-revoked/accepted counts and non-revoked D18 denominator are unchanged.

`User`, `UserRole`, `AuthIdentity` and `AuditEvent` are E01 entities, specified but not yet in
code. `UserRole` is read (visibility) and `AuthIdentity` is read (link suggestion); neither is
written. One migration adds the table and the S01 column.

## 📝 API Contracts

| Entry | Access | Input (zod) | Result |
|---|---|---|---|
| `saveMentorProfileAction` | `mentor.workspace` | `displayName`, `publicWorkUrl`, `stackTags[]`, `description` | redirect `/mentor/profile?saved=1` / `fail(validation_error)` |
| `mentor:profile -- pending` (CLI) | operator shell (as E01 `user:role`) | — | exit 0; one line per awaiting profile: id, owner email, published at, version, preview URL; "No profiles awaiting approval" when empty |
| `mentor:profile -- approve --id <uuid> --version <sha256>` (CLI) | operator shell | uuid, 64 lower-case hexadecimal characters (content fingerprint) | exit 0 "Approved; the page is public while the owner holds mentor"; exit 1 for invalid arguments, unknown id, `not_awaiting_approval`, `owner_not_mentor`, `profile_changed`, `profile_busy`, or a database error |
| `unpublishMentorProfileAction` | `account.self` (owner = actor) | — | server-derived redirect: current mentor → `/mentor/profile`; former mentor → `/account`; no caller URL or Referer accepted |
| `deleteMentorProfileAction` | `account.self` (owner = actor) | `confirm` = `"delete"` (checkbox) | server-derived redirect: current mentor → `/mentor`, former mentor → `/account`; `fail(validation_error)` when not confirmed |
| `/account` own-profile section | `account.self` (owner = actor) | — | own-profile link/unpublish/delete controls, empty when no profile |
| `/mentor` | `mentor.workspace` | — | page (profile card) |
| `/mentor/profile` | `mentor.workspace`, `returnTo: "/mentor/profile"` | `?saved=1` (display only) | page |
| `/mentors/[profileId]` | public | `profileId` uuid path segment | page; malformed, unknown, or not visible to this actor → `notFound()` (404) |

- The approval CLI prints the owner email to the operator's terminal only: it is never logged or
  written to audit `data`. CLI output is the same channel E01's `user:role` uses.
- All three actions also return E01's generic `unauthorized` / `forbidden` / `internal_error`.
  Nothing else is client-visible.
- New `AuditAction`s and `AUDIT_RETENTION` entries:

  | Action | Subject | Retention |
  |---|---|---|
  | `mentor_profile.published` | profile | 365 days |
  | `mentor_profile.approved` | profile (actor `cli:<osUser>`; `data.invitationId` when it started a publish window) | 365 days |
  | `mentor_profile.unpublished` | profile | 365 days |
  | `mentor_profile.deleted` | profile | 365 days |

## 📝 UI/UX

The three profile screens and existing `/account` addition are **frontend** (Tailwind utilities, E01 form primitives). No backend screen:
approval is a CLI.

Use E01’s existing frontend account form/shell as the UI reference. While actions are pending,
E01’s `SubmitButton` disables duplicate submission; errors preserve field values and use
`FormMessage`. Keep labels/confirmation keyboard-accessible and use a single-column form on
small screens. Permission-denied and database-error behavior follows Edge Cases below.

**`/account`**: when an own profile exists, show its visibility status, an owner-preview link
and the same confirmed delete form, plus Unpublish when published. This section needs `account.self`, not `mentor.workspace`.
After deletion it disappears. No other user’s profile can be supplied by id.

**`/mentor`** (replaces E01's "Profile, prices and slots come next"):
- S01's publish-by line, changed by Q11, for a mentor with an accepted invitation: before the
  window starts, "Your two weeks to publish a bookable session start when a founder approves your
  profile."; afterwards, "Publish a bookable session by <date> (UTC)".
- A profile card:
  - no profile: "Create your public profile" → `/mentor/profile`;
  - unpublished: "Your profile is not public" with "Edit and publish";
  - awaiting approval: "Waiting for a founder to approve your first publication. You can keep
    editing; your page goes public, and your two weeks to publish a session start, once it is
    approved." with "Preview" and "Edit" (no
    notification on approval: 1.0 has no email channel; the card changes on the next visit);
  - public: "Your profile is public", "View page" and "Edit" (no copyable URL: sharing is E03-S01).

  (The *hidden* state cannot reach `/mentor`, because that page needs the role; it appears only in
  the owner preview on the public page.)
- "Prices and slots come next" stays as the remaining placeholder line; E02-S03 replaces it.

**`/mentor/profile`:** one form.
- Fields: display name (prefilled from `User.name` when no profile exists); public-work link
  (prefilled with the GitHub suggestion when no profile exists, hint "GitHub, a blog, talks, npm,
  open-source work: any https link"); stack tags as four checkboxes with labels TypeScript, React,
  Python, AI agents; description (textarea, plain text, hint "Plain text. Links and formatting are
  not shown as links.").
- Above the button: "Your name, link, stacks and description will be public at your page's
  address. A founder approves your first publication; later changes go live immediately. People can copy what they see; deleting your profile removes the page, not copies."
- Buttons: "Save and publish" (always). When a profile exists: "Unpublish" (if published) and
  "Delete profile" behind a confirmation checkbox "I understand this deletes my profile and its
  address".
- After saving: `FormMessage` "Published." (approved profile) or "Submitted. A founder will approve
  your page before it goes public." (first publication), plus a "View page" / "Preview" link (the
  link arrives with Phase 2).
- Field errors via `Field` (`aria-invalid`, `aria-describedby`). The entered values are kept on
  error. A missing link shows the field error and nothing is saved or published (AC2).

**`/mentors/[profileId]`** (public, dynamic: `await connection()` before data access):
- `<h1>` display name; the stack tags as text labels; the description with line breaks kept
  (`whitespace-pre-line`) and no autolinking; "Public work" followed by a link that shows the
  hostname and path, `rel="nofollow noopener noreferrer ugc"`, `target="_blank"`.
- One line: "Not taking bookings yet." It is static copy with no session data, and E02-S03
  replaces it with prices and slots.
- No rating, stars, review, testimonial, session count or "verified" badge anywhere (N02, AC3).
- Owner preview (actor owns a non-public profile): banner "Only you can see this page. It is not
  public: <reason>." Reason *unpublished*: link "Edit and publish" to `/mentor/profile`. Reason
  *awaiting approval*: "A founder will approve it soon" and "Edit". Reason
  *hidden* (no mentor role): no editor link, which would be 403; instead "Delete profile" with the
  same confirmation checkbox, so a former mentor can erase their data themselves.
- Operator preview (actor has `mentor.profile.review`, profile awaiting approval, actor not the
  owner): banner "Awaiting approval. Approve with: `npm run mentor:profile -- approve --id <id>
  --version <v>`" with the current version, so the command matches what the operator is reading.
- Caching: profile data and HTML/RSC are request-time only; no `use cache`, ISR or shared
  application/CDN cache. React `cache` only memoizes within a request. Verify production responses
  retain Next’s dynamic `Cache-Control: private, no-cache, no-store, max-age=0, must-revalidate`
  (installed Next guide `01-app/02-guides/cdn-caching.md`) and deployment proxies respect it.
  Unpublish/delete refresh the client route and subsequent navigation; a pre-existing browser
  copy is not a live authorization guarantee.
- Metadata: title via `title.absolute`, "<displayName> · DevMentor mentor" (lesson
  `next-title-template-scope`); `robots: { index: false, follow: false }`. `generateMetadata` and
  the page both call the same `findPublic(profileId, actor)`, memoized per request with React
  `cache`, so a hidden or unknown profile never puts its name into `<title>`; both `notFound()`.
- The link text is the stored `url.host` (punycode) plus the percent-encoded `pathname`, never
  decoded Unicode, so homograph or bidi tricks cannot disguise the visible destination.
- No Open Graph image, share button or copy link (share link = E03-S01).

## 📝 E02-S01 impact (Q11, D31)

What changes in `.ai/specs/2026-12-01-mentor-invitations.md` (partially superseded; S01 is not
implemented, so this lands in this story's PR on top of S01's merged code):

| S01 element | Was | Becomes |
|---|---|---|
| Q6a deadline | publish-by = `acceptedAt` + 14 days | publish-by = `publishWindowStartedAt` + 14 days; not started until the first profile approval (or acceptance, if already approved) |
| Invite page ask | "…within 14 days of accepting (if you accept today: by <today + 14 d> (UTC))" | "By accepting, you agree to publish at least one bookable session within 14 days after a founder approves your profile." No date before acceptance |
| Accept button (grilling Q4/Q8) | "Accept and publish a session by <today + 14 d> (UTC)"; stored `acceptedAt` governs the date | "Accept and commit to publish a session within 14 days of profile approval"; no date, so the UTC-midnight rollover case disappears |
| `accept` | grants `mentor`, records `acceptedAt` | also sets `publishWindowStartedAt = acceptedAt` when the user's profile is already approved (lock order unchanged: invitation → User, then the profile read) |
| `/mentor` line | "Publish a bookable session by <acceptedAt + 14 d>" | see UI/UX above |
| `/backend/invitations` row | publish-by date with days left | publish-by date with days left once started; otherwise "Window not started: accepted N days ago" with current profile reason (not created / awaiting approval / unpublished / hidden). From 14 days after acceptance without a window, or with a window started on or after that UTC date, the row shows "Not published for D18: no approved profile within 14 days" (Q12); after a late approval retain that historical reason plus the current deadline |
| Batch summary | acceptors whose publish-by date has passed | Separate counts: "Deadline elapsed (publication outcome not evaluated here)", "D18 miss: no window within 14 days", and "Window not started, within 14 days of acceptance". Q12 and elapsed counts may overlap; never sum them as failures. S03 evaluates actual bookable publication and the D18 threshold |
| Message template | "…within two weeks of accepting" | "…within two weeks of your profile's approval" |
| S01 Delta "Every invitation asks for a bookable session within two weeks" | acceptance-based scenarios | MODIFIED below |

Unchanged in S01: batches, caps, links, binding, expiry, acceptance authorization/idempotency,
retention and the release gate. Acceptance’s added window stamp is explicitly changed above.

## 📝 Delta

### Capability: mentor-profile

#### ADDED Requirement: A mentor publishes a profile with public work
The system SHALL let a user holding `mentor` save a profile with a display name, one https
public-work link, one to four beachhead stack tags and a plain description. Saving publishes it
at `/mentors/<profileId>`; the first publication of a profile goes public only after a founder
approves it, and later saves go public immediately.

##### Scenario: Save, approve and publish
- WHEN a mentor submits a display name, `https://github.com/jane`, tags TypeScript and React, and
  a description
- THEN `mentor_profile.published` is recorded, `/mentors/<profileId>` is 404 to anonymous visitors
  and shows the owner an "awaiting approval" preview, and `mentor:profile -- pending` lists it
- WHEN a founder runs `mentor:profile -- approve` with that id and the listed version
- THEN `/mentors/<profileId>` shows exactly the submitted values to everyone, and
  `mentor_profile.approved` is recorded with a `cli:` actor

##### Scenario: Approval of a changed profile
- WHEN the mentor edits an awaiting profile after the founder listed it, and the founder approves
  with the old version
- THEN the CLI exits 1 with `profile_changed`, the profile stays awaiting approval, and approving
  with the new version succeeds

##### Scenario: Approval of a revoked owner's profile
- WHEN the owner's `mentor` role is revoked before a founder approves their awaiting profile
- THEN the CLI exits 1 with `owner_not_mentor`, `approvedAt` and any invitation window stay null,
  and after a re-grant the same `approve` command succeeds

##### Scenario: Operator preview
- WHEN an operator opens an awaiting profile's page
- THEN they see the content with the approve command and current version; an operator opening an
  unpublished or hidden profile gets 404

##### Scenario: Edit a published profile
- WHEN the mentor changes the description and saves again
- THEN the page shows the new description immediately, with no new approval; the profile id and
  URL are unchanged, and no second `mentor_profile.published` is recorded

##### Scenario: Concurrent first saves
- WHEN the same mentor submits the form from two tabs at once and has no profile yet
- THEN exactly one profile exists, holding the values of the last committed save, and exactly
  one `mentor_profile.published` is recorded

##### Scenario: Non-mentor
- WHEN a mentee opens `/mentor/profile` or calls the save action, or an anonymous visitor does
  either or calls any profile action
- THEN the mentee gets 403 / `forbidden`, the anonymous visitor is redirected to sign in /
  `unauthorized`, and nothing is stored; a mentee without a profile calling unpublish or delete
  changes nothing and records no audit event

#### ADDED Requirement: Publishing needs a public-work link
The system SHALL refuse to save or publish a profile without a valid https public-work link.

##### Scenario: No link
- WHEN a mentor submits the form with an empty public-work link
- THEN the result is `validation_error` with a field error on the link, no profile is stored or
  changed, and no page is published

##### Scenario: Not an https link
- WHEN the link is `http://example.com`, `javascript:alert(1)`, `https://user:pw@example.com` or
  `https://127.0.0.1`
- THEN the result is `validation_error` on the link and nothing is stored

#### ADDED Requirement: Mentor pages show no ratings and only beachhead tags
The system SHALL render mentor pages without any rating, review, score or session count, and
SHALL accept and show only the stack tags TypeScript, React, Python and AI agents.

##### Scenario: Page content
- WHEN anyone opens a public mentor page
- THEN it contains the display name, tags, description and public-work link, and no rating,
  review, star, score or session-count element

##### Scenario: Tag outside the beachhead
- WHEN a mentor submits `stackTags=golang` (crafted request) alongside a valid tag
- THEN the result is `validation_error` and nothing is stored; a direct database insert with
  that tag violates the check constraint

#### ADDED Requirement: Only public profiles are visible
The system SHALL show a mentor page only while the profile is published and its owner holds
`mentor`, and has been approved once, and SHALL otherwise answer exactly as for an unknown id
(404), except to the owner and, for a profile awaiting approval whose owner still holds mentor, to operators.

##### Scenario: Unpublish
- WHEN the mentor unpublishes
- THEN the page returns 404 to everyone else, shows the owner a "not public" preview, and
  `mentor_profile.unpublished` is recorded; saving again re-publishes at the same URL without a
  new approval

##### Scenario: Mentor role revoked
- WHEN an operator revokes the owner's `mentor` role with E01's CLI
- THEN the next request for the page returns 404 to others, with no change to the profile row

##### Scenario: Unknown or malformed id
- WHEN someone opens `/mentors/<random uuid>` or `/mentors/abc`
- THEN both return the same 404 as a hidden profile

##### Scenario: Not indexed
- WHEN a public mentor page is rendered
- THEN its HTML carries `noindex, nofollow` robots metadata

#### ADDED Requirement: Mentor profile data is removable and bounded
The system SHALL let the mentor delete their profile, delete it with their user, and delete it in
daily cleanup more than 90 days after the owner's `mentor` role was revoked (as first recorded
by cleanup), unless the role is back. The owner SHALL be able to delete it even after losing the role.

##### Scenario: Mentor deletes the profile
- WHEN the mentor confirms "Delete profile"
- THEN the row is gone, the old URL returns 404, `mentor_profile.deleted` is recorded with no
  profile text, and a later save creates a new id and URL that awaits approval again

##### Scenario: Former mentor deletes their hidden profile
- WHEN the owner's `mentor` role has been revoked and they confirm "Delete profile" on the owner
  preview
- THEN the row is gone without waiting for cleanup, and `mentor_profile.deleted` is recorded

##### Scenario: Cleanup after leaving the role
- WHEN `auth:cleanup` runs over profiles of (a) a current mentor untouched for 200 days; former
  mentors whose role loss was stamped (b) 91, (c) exactly 90 and (d) 89 days ago; (e) a former
  mentor not yet stamped, last edited 300 days ago; and (f) a stamped profile whose owner was
  re-granted `mentor`
- THEN only (b) is deleted; (e) is stamped with the run time and kept; (f)'s stamp is cleared; a
  second run changes nothing; output contains counts only. Seed each former mentor's matching
  `role.revoked` audit event at or before its observed stamp (and the re-grant for (f)), so the
  fixtures test deletion rather than the missing-evidence error path

##### Scenario: Mistaken revoke undone
- WHEN a mentor whose profile was last edited a year ago is revoked, cleanup runs, and the role is
  re-granted 30 days later
- THEN the profile was never deleted, is public again on the next request, and the next cleanup
  clears its stamp

##### Scenario: User deletion
- WHEN the owner's `User` row is deleted (#32)
- THEN the profile row is deleted by the FK cascade

##### Scenario: Re-grant and revoke between cleanup runs
- WHEN a former mentor's stamp is 89 days old, they regain mentor and lose it again before cleanup
- THEN cleanup detects the later mentor revocation audit event, resets the observed stamp to its
  run time, and retains the profile for the new episode; revoking only operator never resets it

##### Scenario: Save after a revoke
- WHEN save passed its guard, revoke commits while save waits for User, and save resumes
- THEN save returns forbidden and neither profile content nor retention stamp changes

##### Scenario: Residual audit and restore erasure
- WHEN the owner deletes a profile and its approval event is 364 days old
- THEN the live profile is gone, the audit event remains only until strictly after its creation +
  365 days, and the erasure record is replayed before a backup restore may serve that profile
- THEN the release evidence identifies the lawful basis, actual backup expiry and #32 treatment
  of residual audit/invitation identifiers; no real-profile release proceeds without that evidence

### Capability: mentor-invitations

#### MODIFIED Requirement: Every invitation asks for a bookable session within two weeks
The system SHALL show the invitee, before and after acceptance, the ask to publish at least one
bookable session within 14 days after a founder approves their profile. It SHALL start that
window once, at the first approval of the accepted mentor's profile (or at acceptance if the
profile is already approved), and never move it. It SHALL show the operator each acceptor's
publish-by date, or that the window has not started, per batch, and SHALL count an acceptor as
not published once 14 days have passed since acceptance without a started window.

##### Scenario: Ask and deadline
- WHEN an invitee accepts on UTC date D and a founder approves their profile on UTC date A > D
- THEN the invite page and button asked them to publish within 14 days of profile approval with no
  date; until A, `/mentor` says the window starts at approval and `/backend/invitations` shows
  "Window not started: accepted N days ago"; from A, both show "by A + 14 days (UTC)"

##### Scenario: Window is not reset
- WHEN the mentor deletes their approved profile and a founder approves a new one on a later date
- THEN the publish-by date stays A + 14 days

##### Scenario: Already approved at acceptance
- WHEN a former mentor whose approved profile still exists accepts a new invitation on date D
- THEN the window starts at D, and the publish-by date is D + 14 days

##### Scenario: Deadline passes
- WHEN the publish-by date passes (E2E: first back-date `accepted_at` 20 days, then `publish_window_started_at` 15 days, preserving window ≥ acceptance)
- THEN the row and elapsed-deadline counter change, the mentor keeps their role, and no claim
  about bookable publication or D18 success/failure is inferred from elapsed time alone
- WHEN a late-approved acceptor is both a Q12 miss and past their own deadline
- THEN each separate counter includes the invitation once; no combined failure total is shown

##### Scenario: No window 14 days after acceptance
- WHEN a mentor accepted on UTC date D has no approved profile on D + 13 and on D + 14 (E2E:
  `accepted_at` back-dated)
- THEN on D + 13 they are counted as "window not started, within 14 days"; on D + 14 they are
  counted as not published, and their row says "Not published for D18: no approved profile within
  14 days" with current profile reason (not created / awaiting approval / unpublished / hidden)
- WHEN a founder approves their profile on D + 20
- THEN the mentor sees "Publish a bookable session by D + 34 (UTC)", and the batch summary still
  counts them as not published for D18

##### Scenario: Approval rolls back
- WHEN the approval transaction fails after stamping the window (audit insert rejected)
- THEN neither `approvedAt` nor `publishWindowStartedAt` is set, and the CLI exits 1

Frozen by: `packages/e2e/tests/invitations.e2e.ts` (S01's "Ask and deadline" and "Deadline
passes" cases) and S01's unit tests for the invite page, the `/mentor` line and the batch summary.

##### Scenario: Acceptance races approval; latest invitation wins
- WHEN first acceptance or re-invitation commits after approval selected its candidate but before
  approval obtains User, approval re-reads the changed latest invitation
- THEN it rolls back and retries from invitation → User → profile; after success the latest
  accepted invitation has a window and older invitations are unchanged
- WHEN the latest accepted invitation is already stamped and an older one is not
- THEN approval never stamps the older one; the latest window is unchanged

## 📝 Requirement traceability

| Requirement / source | Delivery | Observable oracle |
|---|---|---|
| #16 AC1, R04; Q6 approval refinement | Steps 1–6 | Accept invitation → save → owner preview/anonymous 404 → approve current fingerprint → exact submitted fields public |
| #16 AC2 | Steps 2, 5 | Empty or invalid link returns field validation error with no row/change |
| #16 AC3, R16/N02 | Steps 2, 6 | Only four tag labels; invalid enum insert rejected; no rating/review UI or structured data; user text preserved |
| Ownership, visibility and erasure | Steps 3, 5, 6, 9 | Owner-only mutations; revoked save denied under lock; hidden metadata 404; `/account` deletion works after revoke |
| Q7 retention episodes and Q8 audit | Steps 3, 9 | Fixed-clock >90 and >365 boundaries; regrant/revoke between runs; audit rollback; User cascade; repeat cleanup |
| D31/Q11 window, Q12 sticky miss; S01 historical counts | Steps 7–8 | Acceptance/approval race, latest-before-filter, immutable stamp, D+13/14 UTC boundary, overlapping flags counted separately; original batch denominator unchanged |
| Lawful processing, residual identifiers and backup erasure | Steps 9–10 release gate | Founders record privacy/retention approval, actual backup expiry and a restore drill that cannot resurrect a deleted profile |

## 📝 Edge Cases & Failure Scenarios

| Case | Behavior |
|---|---|
| Mentor deletes in one tab while editing in another, then saves | The save creates a new profile with a new id and URL. The old link stays 404. This is intended: deletion kills the address. |
| Save races with the CLI revoking `mentor` | Both lock User. If save commits first, a subsequent revoke hides the page. If revoke commits first, the under-lock role check rejects save with `forbidden`; content and retention stamp stay unchanged. |
| Mentor re-granted after revoke | Within 90 days of the revoke the profile reappears unchanged, still published and approved, and the next cleanup clears the stamp. After cleanup has deleted it, a new profile needs approval again. At exactly 90 days from the observed stamp it still exists; later presence depends on the next successful cleanup, not merely elapsed calendar time. |
| Mentor never submits a profile, or it is never approved | The window never starts. From 14 days after acceptance the mentor counts as not published for D18 (Q12), shown with the reason. |
| Mentor submits early but the founders approve after 14 days | Also a D18 miss: the rule counts any acceptor without a started window at 14 days, whatever the cause. The row shows "awaiting approval", so the founders can see it was their delay, and `pending` lists each profile's publish time. Founders approve within days to avoid it. |
| Mentor granted `mentor` by the CLI (no invitation) | No publish window and no line on `/mentor`; approval stamps nothing. |
| Two accepted invitations for one user (re-invited after a revoke) | Select the latest accepted invitation first; stamp it only when its window is null, never an older row. If the profile is still approved at the re-acceptance, S01's accept stamps it at acceptance. |
| Founder approves while the mentor saves | Both lock the owner's User row. If changed content saves first, the fingerprint changes and approval fails with `profile_changed`. If the approval commits first, the save is a normal post-approval edit and goes live immediately. An identical-content save preserves the fingerprint and remains approvable; changed content cannot be approved with the old token. |
| Mentor unpublishes while awaiting approval | No longer pending; `approve` exits 1 `not_awaiting_approval`. Re-publishing puts it back in the queue. |
| Founder does not approve (content unsuitable) | No reject command. The founder tells the mentor directly; the mentor edits (new version) or the founder revokes `mentor` (R18 log). An unapproved profile is never public. |
| Approval for a profile whose owner lost `mentor` | Refused: exit 1 `owner_not_mentor`, nothing written, no window started (Q13). After a re-grant the founder approves with the same version. |
| Former mentor wants their data gone now | The owner preview offers "Delete profile" (`account.self`); no wait for cleanup. |
| GitHub login renamed after the suggestion was saved | The saved link is the mentor's own data and is not rewritten. A new suggestion appears only when no profile exists. |
| `githubLogin` missing (identity row without a login) | No suggestion; the field is empty. |
| Description with an email or phone number | Allowed. It is the mentor's chosen public text, under the consent note. |
| Phishing or abusive link or text | Caught at first approval (Q6). After approval, edits are not reviewed: the founders revoke `mentor` with the CLI and log it (R18), and the page hides on the next request. |
| Very long words or RTL/emoji in the name | Length limits apply; CSS `break-words` keeps the layout. No other normalization. |
| A crafted request with more than four tags or duplicates | Deduplicate and require 1–4 distinct known tags; a fifth submitted known duplicate is harmless, while any unknown value is rejected before deduplication. Direct storage rejects more than four array items. |
| Database down | `/mentor`, `/mentor/profile` and `/mentors/*` fail closed (500). The site header degrades as in E01. Actions return `internal_error` and nothing is partially written. |
| Audit write fails after the profile write | The transaction rolls back, nothing is published, `internal_error` is returned, and the mentor retries. |
| Prefetch or link preview of `/mentors/<id>` | Read-only page; no state change. |
| GitHub unconfigured (local dev) | Nobody can hold `mentor` (E01), so the editor is unreachable. E2E uses E01's fake GitHub server and the CLI grant. |

## 📝 Risks & Impact Review

- **Hard to reverse:** the `/mentors/<uuid>` URL shape once mentors share it (Q1;
  `BACKWARD_COMPATIBILITY.md` §2: a later slug must be an alias, and the uuid route must keep
  working), the `mentor_profile` table (§3), and the stack-tag check (tied to R16).
- **Scope boundary with E02-S03 and E03-S01:** this story adds no prices, slots, "bookable" state,
  booking button, list, filter, share button or indexing. "Not taking bookings yet" is static copy.
  S03 must require `isPublic` as its profile prerequisite and define prices, slots, payment
  prerequisites, bookable-publication evidence/timing and unpublish effects in its own spec.
  This spec does not prescribe S03's complete bookable predicate or publication timestamp.
- **D18 interplay:** a profile is a step toward, not the same as, "publishing a bookable session".
  The `mentor_profile.published` audit date helps the founders read the batch, but the D18 count
  stays S03's.
- **Personal data published on the open web:** mitigated by mentor-typed fields only, an explicit
  consent note, unpublish/delete, `noindex`, and bounded retention (Q7). Accepted: copies made
  outside DevMentor cannot be recalled.
- **Publish window moved to approval (Q11, D31):** founder latency no longer shortens a mentor's
  two weeks, so D18 measures mentors. A mentor who never gets an approved profile counts as not
  published 14 days after acceptance (Q12), so nobody leaves the denominator. Remaining cost: if
  the founders take more than 14 days from acceptance to approve a submitted profile, that mentor
  is counted as a miss; the row shows "awaiting approval" so the readout can be qualified, and the
  founders run `pending` regularly. This supersedes the S01 design (merged documentation, with implementation still pending) and an active rule (R17/D18), recorded in D31 and
  the `Supersedes:` line.
- **Edits after approval are not reviewed (Q6):** a mentor can change an approved page to
  something unsuitable. Accepted per the product owner; takedown is the role revoke. R18's "more
  than one manual action a day for a week" trigger applies to approvals and takedowns.
- **Account name vs. display name:** the header still shows E01's `User.name`, while the page
  shows `displayName`. The two may differ, and that is intended.
- Q1–Q12 were decided by the product owner. The design follows repository architecture rules: E01 primitives
  only, no new dependency, no new env var, the frontend uses Tailwind utilities only.

## 📝 Decisions in play

- **R04/N02**: delivered by this plan. A required public-work link and a plain description; no ratings
  anywhere (AC3).
- **R16/D24**: delivered as a fixed four-value tag enum with a database check.
  `decisions/D24-beachhead.md` is missing (#33).
- **R13/D21**: not implemented here. This story provides the page and tags that the list and
  share link (E03-S01) build on, without listing or slugs.
- **R07/D08, D30**: respected. Only `mentor` holders, all GitHub-verified, can publish.
- **R17/D18**: partially superseded by **D31** (active, product owner 2026-12-01): the two-week
  window starts at founder approval of the profile. Batches of 20, the two-week length and the stop
  rule are unchanged. This story is half of S01's release gate (Q9).
- **R18/D19**: first-publication approval is an operator CLI action recorded in the audit log;
  takedown is a manual CLI action logged in the shared note (Q6).
- **D26** (third-party code) does not apply: no session content here.
- Superseded: R17/D18's window start (by D31) and the matching E02-S01 sections. Approver: the
  product owner, who decided Q1–Q12 on 2026-12-01 (lesson `product-owner-approves-decisions`).

## 📝 Migration & Backward Compatibility

- One forward migration adds `mentor_profile` with its checks, the unique `user` and the
  cascade FK, and the nullable `mentor_invitation.publish_window_started_at` with its check, plus
  the snapshot. It is additive; existing accepted invitations (if S01 has been used) get null,
  that is "window not started", and the founders start them by approving those mentors' profiles.
  Any of them accepted more than 14 days before deployment count as D18 misses under Q12; S01's
  release gate means batch 1 is not sent before this ships, so no such rows are expected.
  E01 tables, existing exports, guards and env vars stay compatible. S01 gains the column and
  changed acceptance/readout behavior described above; E01’s role audit payload may gain
  `data.role` to make retention episode lookup reliable. Its existing readers remain compatible.
  If pre-extension role events cannot identify the role, do not guess/backfill them as mentor
  events: block real-profile release until that cohort has reliable evidence or an approved
  retention migration. New invited cohorts cannot encounter this under S01's release gate.
  The new service registration, policy and audit actions are additive.
- Verify migrate/down/migrate on a throwaway PostgreSQL with E01 **and S01** applied: the table and checks
  disappear and return; E01 data survives. Once profiles exist, the rollback is a forward
  corrective migration, because a down migration would erase mentors' pages.
- `auth:cleanup` keeps its arguments, exit codes, batch limits and output contract; it adds
  counts (stamped/reconciled, cleared, deleted, errors) without removing existing output fields.
  Characterize the shipped output first; update exact-output tests and document additive counts. `BACKWARD_COMPATIBILITY.md` §2 gains
  `/mentor/profile` and `/mentors/[profileId]`; §3 gains `mentor_profile`; §5 gains
  `npm run mentor:profile` (`pending`, `approve --id --version`).

## 📋 Phasing

Starts after E01 Phase 4 and E02-S01 are merged. **One implementation PR** with three committed checkpoints and
one journal `.ai/runs/<start-date>-mentor-profile-impl.md`. Checkpoints are internal commits,
not separate releases: approval must not be used with real invitees until Phase 3 and S03 are live.
Implementation remains no-go until E01 Phase 4/S01 are merged and the revised spec is approved;
real-profile release also requires the GDPR evidence above.

1. **Phase 1 – Mentor edits and publishes; founder approves.** Entity, service, policy, editor,
   `/mentor` card, approval CLI. Leaves the app working: profiles can be saved and approved, but no
   public page exists yet (the card's "View page" link is added in Phase 2). Exit: editor,
   approval, ownership and concurrency tests pass; no real-invitee activation at this checkpoint.
2. **Phase 2 – Public page.** `/mentors/[profileId]` with owner and operator previews. Leaves the
   app working: approved test profiles are public; S01’s legacy window behavior still runs
   from acceptance at this internal checkpoint. Exit: anonymous/owner/operator visibility and
   metadata tests pass. Approval-based window behavior is activated only with Phase 3.
3. **Phase 3 – Publish window, retention and wrap-up.** Characterize S01's publish-by behavior,
   move the window start to approval (Q11) with the S01 changes, cleanup rule, docs, archive.
   Exit: D31 window/retention regression tests and all validation pass; the approved refinement
   of #16’s AC1 is demonstrated end to end. Close #16 only in the implementation PR, not this
   design-review commit.

## 📋 Implementation Plan

### Phase 1 – Mentor edits and publishes; founder approves
1. **Entity + migration.** `MentorProfile` and `StackTag` (registered in `entities/index.ts`),
   `npm run db:migration:create -- --name mentor-profile`, reviewed SQL (checks, unique `user`,
   cascade FK, nullable `approved_at` and `mentor_role_lost_at`; `mentor_invitation.publish_window_started_at`
   with its check), snapshot. Unit tests for the entity definition. Integration:
   migrate/down/migrate with E01 and S01 applied; direct inserts violating each check (tag `golang`,
   five tags, empty array, `http://` link, 1,001-character description) are rejected.
2. **Input schema, tags, policy, audit.** `profile-input.ts` with every rule and message from the
   table, `stack-tags.ts`, `policies/mentor-profile.ts`, `mentor.profile.review` → operator, four
   `AuditAction`s with retention
   (typecheck forces them). Unit tests: each valid and invalid case in the Delta (empty, `http:`,
   `javascript:`, userinfo, IP literal, 2,049 characters; tag dedupe, order, unknown, zero, five;
   name and description limits, control characters, `\r\n`); policy allows public, owner, and
   operator only for awaiting approval; denies others; mentor and mentee lack `mentor.profile.review`.
3. **`MentorProfileService`** registered `.scoped()` in `Cradle`: `getOwn` (with suggestion),
   `save`, `unpublish`, `delete`, `listPending`, `approve`, `isPublic`. Unit tests with `fixedClock`
   and a recording EM: User lock before profile access, `publishedAt` set only on the null → set
   transition, `approvedAt` kept across edits/unpublish/re-publish, `mentorRoleLostAt` cleared by
   save, audit only on transitions, idempotent unpublish/delete, audit `data` free of profile text;
   `approve` for unknown id, `not_awaiting_approval` (unpublished, already approved),
   `owner_not_mentor` (no writes, no window; same version succeeds after re-grant), `profile_changed`, retry exhaustion `profile_busy`, success. Equal-clock content edits change
   the fingerprint, identical content preserves it, and cleanup-only stamps do not change it.
   Revoke after guard but before save preserves content and retention stamp and returns forbidden.
   Integration (real PostgreSQL, black-box, as in E01/S01): two concurrent first saves give one
   row and one `published` event. Mechanism, as in E01/S01: the test holds `SELECT … FOR UPDATE` on
   the mentor's `user` row from its own `pg` connection, submits the form from two tabs of the same
   agent-browser session, then releases the lock; an audit failure (SQL fixture rejecting the
   `mentor_profile.published` insert) rolls back the profile write; an approval racing a save (lock held on the User row) ends in
   `profile_changed` or a post-approval edit, never an approval of unseen content.
4. **Approval CLI.** `src/cli/mentor-profile.ts` and the `mentor:profile` script, on E01's
   `user:role` pattern. Unit tests: argument parsing (missing/invalid `--id`, `--version`, unknown
   subcommand), `pending` output including the empty case, exit codes, `closeOrm()` on success and
   failure. Integration: `pending` → `approve` against the ephemeral database; the stale-version
   exit 1, malformed fingerprint and same-millisecond changed-content rejection. Verify CLI
   success/failure and pool closure on a disposable `npm ci --omit=dev` install, as E01 requires.
5. **Editor and `/mentor` card.** `/mentor/profile` page, actions and `_components/`; `/mentor`
   card states (keeping S01's publish-by line if present). Unit tests (jsdom): prefill from
   `User.name` and the GitHub suggestion only without a profile, field errors with values kept,
   the AC2 empty-link error, the consent note, the delete confirmation, the card states. E2E
   `mentor-profile.e2e.ts`: a mentor (fake GitHub + CLI grant) saves a profile and sees
   "Submitted" and the awaiting card; after `approve`, the card says public; an empty link shows the field error and the `mentor_profile` table stays empty;
   a mentee gets 403 on `/mentor/profile`. `pageErrors()` empty.

### Phase 2 – Public page
6. **`/mentors/[profileId]` + `findPublic`.** Public `definePage`, `connection()`,
   `generateMetadata` (absolute title, noindex). Unit tests: each visibility state (public,
   awaiting approval, unpublished, hidden after revoke, unknown, malformed → `notFound()`), owner
   preview banner and reason, operator preview with the approve command and current version (and
   404 for an operator on unpublished or hidden profiles), plain-text rendering (a description containing `<script>` and a URL renders as text, no
   anchor), link `rel`/`target` and punycode link text, robots metadata, and `generateMetadata` giving
   no display name for hidden or unknown ids. AC3 check, used in unit and E2E tests: assert no rating/review/testimonial/session-count
   component, accessible widget or `aggregateRating`/`review` structured metadata is rendered;
   every tag label is one of the four. Scan only app-owned fixed copy, excluding display name,
   URL and description. A fixture named "Star Reviewer" with a description mentioning reviews
   must render verbatim and still pass. No regex can forbid approved free-text words. E2E
   (extends step 5): before approval an anonymous browser gets 404 and the operator sees the
   preview; after approval the page shows exactly the submitted values (AC1); a later edit shows
   immediately;
   the page has no rating/review component or structured metadata (AC3); unpublish → 404 for an anonymous browser and a
   preview for the owner; re-save → same URL public again; CLI revoke → 404; delete → 404 and a
   new save gets a new URL that awaits approval; a revoked owner discovers their profile through `/account`, deletes from that page or the
   owner preview, and reaches `/account` without 403. Operator pending excludes hidden profiles;
   operator preview denies hidden/unpublished profiles in both HTML and metadata. Assert dynamic
   private/no-store response headers and anonymous 404 immediately after unpublish/delete. One path
   through S01: accept an invitation → save → approve → view.
### Phase 3 – Publish window, retention and wrap-up
7. **Characterize S01's publish-by behavior.** Run S01's existing "Ask and deadline" / "Deadline
   passes" e2e cases and its unit tests for the invite page, `/mentor` line and batch summary green
   on the unchanged code; commit alone (Frozen by).
8. **Publish window from approval (Q11).** `approve` locks and stamps the invitation; S01's accept
   stamps when the profile is already approved; S01's copy, button, `/mentor` line, row and batch
   summary change per "E02-S01 impact"; the characterized tests are updated to the MODIFIED
   scenarios. Unit tests: no window before approval, stamp at first approval, never reset by
   delete/recreate or a second approval, stamp at acceptance for an already-approved profile, CLI
   mentors untouched, latest-invitation choice, "window not started" display and the Q12 rule at
   D + 13 (in time), D + 14 (miss), a window started on D + 14 (miss) and D + 13 (not a miss),
   and stickiness after a late approval, including approval on D + 13 at 23:59 UTC versus
   D + 14 at 00:00 UTC and overlapping miss/elapsed flags, with both historical and current
   reasons (no profile, awaiting approval, unpublished, hidden, now approved). Keep S01’s
   total-issued/non-revoked/accepted counts stable through these changes and cleanup.
   Integration: approval rollback leaves neither stamp; coordinate first acceptance, new
   re-invitation and idempotent acceptance against approval with pg locks/barriers. Assert no
   deadlock, no approved latest invitation missing a window, and older unstamped rows unchanged
   when the latest row is already stamped; exhaustion changes neither stamp. E2E accept → save
   → approve → `/mentor` and
   `/backend/invitations` show approval + 14 days.
9. **Cleanup rule.** `auth:cleanup` stamps, clears and deletes as in Data Model, within E01's batch
   limits. Unit tests: stamp only when the role is missing and the stamp is null or predates the latest mentor revoke; clear on re-grant;
   delete at the first run strictly after 90 days from the stamp, keep at 89 and exactly 90;
   a daily run just before initial stamp + 90 and the next run demonstrate the up-to-92-day
   revocation bound; a current mentor untouched for
   200 days is never stamped; a re-grant committed while cleanup waits on the User lock keeps the
   profile. Re-grant and revoke between runs resets an old stamp from the latest mentor event;
   an operator revoke does not reset it; missing mentor revocation evidence keeps data and alerts.
   Audit purge keeps at exactly `event.createdAt + 365 days` and deletes strictly later; old
   approval events expire from creation, not deletion of their profile. Integration: run the real CLI against the ephemeral database with the Delta fixtures
   (a)–(f) and the mistaken-revoke scenario (back-dating `mentor_role_lost_at`), run it twice;
   delete a `User` and observe the cascade. Include re-grant/revoke-between-runs and audit
   expiration fixtures. Before real-profile release, capture privacy/retention sign-off, daily
   cleanup schedule/overdue alerts and the backup restore-erasure drill evidence.
10. **Docs.** AGENTS.md "Access & entry points": mentor visibility is `MentorProfileService.isPublic`;
   do not re-derive it; first publication needs `mentor:profile -- approve`, and founders run
   `pending` regularly during a batch; the publish window starts at approval (D31). `BACKWARD_COMPATIBILITY.md` §2/§3/§5 entries. Comment on #32:
   the profile cascades with the user; deletion lock order is invitation → User → profile
   (cascade), consistent with S01; `mentor_profile.*` audit events keep `actorUserId` and the profile
   id until each event’s creation-based 365-day cutoff; approved may also retain `invitationId`.
   Document the #32 residual-identifier and backup-erasure release gate (tracked under #32, Q17). Record the #17 (S03)
   handoff locally: reuse `isPublic` as the profile prerequisite, define bookable publication and
   timing evidence, combine Q12 misses without double-counting, own the D18 readout and threshold
   (Q16), and resolve unpublish effects.
   Posting tracker comments requires authorization during implementation; this review posts none.
11. **Archive the Delta** into `.ai/specs/capabilities/mentor-profile.md` and apply the MODIFIED
   requirement to `.ai/specs/capabilities/mentor-invitations.md` (created by S01's archive step),
   move this spec to `implemented/`, and add lessons for any pitfalls.

Every step passes `npm run lint`, `typecheck`, `build` and `test:coverage` (100 %). Steps 1, 3–9
also run `npm run test:integration`.
