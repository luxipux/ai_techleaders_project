# Mentor profile with public work (E02-S02)

Status: draft (2026-12-01; autonomous run with self-review fixes; product owner accepted Q1–Q5 and Q8–Q10, overrode Q6 (founder approval of the first publication) and Q7 (90 days from role revocation), and decided Q11 (publish window starts at approval, D31) and Q12 (no window 14 days after acceptance counts as not published); no open questions remain)
Issues: #16 (E02-S02), epic #9 (E02)
Source: `.ai/specs/product-brief.md` (R04/N02, R16/D24, R13/D21, R07/D08, R17/D18, D30), `.ai/specs/backlog.md`
Extends: `.ai/specs/2026-11-27-accounts-and-access.md`
Supersedes: `.ai/specs/2026-12-01-mentor-invitations.md` — sections: publish-by start (Proposed Solution Q6a and grilling Q4/Q8; Delta requirement "Every invitation asks for a bookable session within two weeks"; UI copy for the ask, the accept button, the `/mentor` line and the batch summary; message template), per D31
Decision record: `.ai/specs/research/decisions/D31-publish-window-starts-at-approval.md` (active; partially supersedes R17/D18)

## 📝 TLDR

Today a mentor (someone who accepted an E02-S01 invitation, or a founder granted `mentor` through
E01's CLI) lands on E01's empty `/mentor` placeholder. They cannot say who they are, and DevMentor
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
decided all of them on 2026-12-01 (marked **PO**); none remain open.

| # | Question | Default chosen | Why | |
|---|---|---|---|---|
| Q1 | What URL does a mentor page have? | `/mentors/<profile uuid>`. No vanity slug in this story; E03-S01 (share link, R13) may add a slug as an **additional** alias. | A uuid route can gain an alias later without breaking sent links. A slug chosen now would fix rename, reserved-word and redirect rules before the share-link story designs them. | **PO 2026-12-01: default accepted.** |
| Q2 | Is a published profile public before the mentor is bookable (prices and slots arrive in E02-S03)? | Yes, at its URL, but **unlisted** (no list exists until E03-S01) and served with `robots: noindex`. The page says the mentor is not taking bookings yet. E03-S01 decides indexing and listing. | AC1 requires the page to show the profile. `noindex` keeps personal data out of search engines until the product actually offers sessions. S01's release gate means invitees reach this only once S03 is live. | **PO 2026-12-01: default accepted.** |
| Q3 | Which name does the page show? | A profile-specific `displayName` (1–100 characters), prefilled from E01's `User.name`. | E01 sets `User.name` once from GitHub (sometimes only the login) and offers no way to edit it. The mentor should publish only what they typed and saw (consent before publication). | **PO 2026-12-01: default accepted.** |
| Q4 | Which fields does a profile have? | Exactly: display name, **one** public-work URL (`https://` only), 1–4 stack tags from the fixed four, and a plain-text description of 1–1,000 characters. No photo, headline, employer, timezone, languages or extra links. | Matches R04 ("a link to public work and a plain description") and R16 with no uploads, no outbound fetches, and no extra personal data. A timezone belongs with slots (E02-S03). | **PO 2026-12-01: default accepted.** |
| Q5 | Drafts, or publish-on-save? | No drafts. One form submits **"Save and publish"**, which validates every field. A profile row exists only in a valid state. "Unpublish" hides it and keeps the data. "Delete profile" erases it. Unpublish and delete stay available to the owner after they lose the role (see API Contracts). | This is the smallest state model that satisfies AC2: a profile without a link cannot be published because it cannot be saved at all. Unpublish and delete give the mentor control over a public page with personal data. | **PO 2026-12-01: default accepted.** |
| Q6 | Do operators review a profile before it goes live? (The mentor-list note says invitations wait for "the first-profile check".) | **The first publication of a profile needs a founder's approval, given through a CLI; later edits, unpublish and re-publish do not.** A founder lists pending profiles (`npm run mentor:profile -- pending`), previews each on its page, and approves it (`npm run mentor:profile -- approve --id <id> --version <v>`). Approval belongs to the profile row, so delete-and-recreate needs a new approval. Takedown after approval stays E01's `npm run user:role -- revoke --role mentor`, logged in the shared operator note (R18). | The CLI matches E01's operator tooling (`user:role`) and needs no backend screen. The `--version` check stops a founder from approving content that changed after they read it. Binding approval to the row closes the delete-and-recreate bypass. | **PO 2026-12-01: overridden** (autonomous default was no review). |
| Q7 | How long is a profile kept after its owner stops being a mentor? | **90 days counted from role revocation.** The page disappears immediately, because visibility requires the `mentor` role. Daily `auth:cleanup` stamps `mentorRoleLostAt` the first time it sees a profile whose owner holds no `mentor` role, clears the stamp if the role is back, and deletes the profile once the stamp is more than 90 days old. The owner can delete it themselves at any time, even without the role. A profile is deleted with its user (#32, FK cascade). | A re-grant within 90 days of the revoke restores the profile unchanged, whatever its last edit date. The stamp is taken by cleanup, not inside E01's `RoleService.revoke`, so E01's contract is unchanged. With daily cleanup the stamp is at most one day after the revoke. Deletion therefore happens 90–91 days after revocation, never earlier, and later only if cleanup runs are missed (E01 requires daily scheduling with failure alerts). | **PO 2026-12-01: overridden** (autonomous default counted from the last edit). |
| Q8 | What is audited? | `mentor_profile.published` (the mentor publishes or re-publishes), `.approved` (a founder, via the CLI), `.unpublished` and `.deleted`, with ids only, kept 365 days. Content edits to an already published profile are not audited, and cleanup deletions are counted but not audited, as in E01. | It answers "when did this mentor go live" for the founders' D18 readout without copying personal data into the log. | **PO 2026-12-01: default accepted.** |
| Q9 | Should this story pre-fill the public-work link from GitHub? | Yes, as a suggestion only: on the first visit the field is pre-filled with `https://github.com/<githubLogin>` from E01's `AuthIdentity`, and nothing is saved until the mentor submits. | "My GitHub is my profile" (mentor interview). Mentors always have GitHub (D30), so the suggestion is free and needs no network call. | **PO 2026-12-01: default accepted.** |
| Q10 | Split this story into the editor and the public page? | No. Neither ships value alone: AC1 needs both. One spec, one implementation PR with two phases. | Scope-cohesion check (skill rule). | **PO 2026-12-01: default accepted.** |
| Q11 | When do a mentor's two weeks to publish a bookable session start (E02-S01 says at acceptance)? | **At founder approval of the first publication of their profile (D31).** Recorded once as `publishWindowStartedAt` on the accepted invitation and never reset; if the profile is already approved when the mentor accepts (re-invitation), it starts at acceptance. | With approval in the path (Q6), a start at acceptance would spend the mentor's two weeks on founder latency and make D18 measure it. | **PO 2026-12-01: decided** (replaces the earlier "document the risk" approach); partially supersedes R17/D18 and E02-S01, see S01 impact. |
| Q12 | How do accepted mentors whose window never starts (no profile submitted, or never approved) count for D18? | **They count as not published once 14 days have passed since acceptance without a started window.** Derived from the stored dates, no new column: an accepted mentor is a D18 miss when `publishWindowStartedAt` is null and `acceptedAt + 14 days` has passed, or when the window started later than `acceptedAt + 14 days`. The count is sticky: a later approval gives the mentor their own deadline, but does not undo the D18 miss. `/backend/invitations` shows why (no profile, or awaiting approval). | Keeps every acceptor in D18's measurement. A mentor who does not engage within two weeks fails the check, as R17's original wording intended. | **PO 2026-12-01: decided** (overrode the default of showing them separately). |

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
  E02-S03 are live. This story is half of that gate and adds no gate of its own. Approval time no
  longer reduces a mentor's two weeks (Q11), but slow approval still delays the batch's D18 readout,
  so the founders run `mentor:profile -- pending` regularly while a batch is open.
- **Unblocks E02-S03 (#17)**, which must treat "published profile" (below) as a precondition of
  "bookable". It also unblocks E03-S01 (#19), which reuses the visibility predicate for the list
  and may add a share-link alias.
- `domain-foundation` (E01 follow-up) is not needed: no money, settings or lifecycle helper.

## 📝 Problem Statement

- **#16 acceptance criteria:**
  1. Given an invited mentor, when they save a profile with a public-work link, tags and
     description, then it shows on their mentor page. The design holds for any `mentor` holder;
     "invited" is how the role is obtained (S01), not a separate check. Most tests use E01's CLI grant;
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
- `.ai/specs/2026-12-01-mentor-invitations.md`: draft, not implemented. Its only touch point is
  the `/mentor` publish-by line, which this spec keeps.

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
  `publishWindowStartedAt` on their latest accepted invitation whose window has not started, in
  the approval transaction. Publish-by = that stamp + 14 days (calendar date, UTC, as in S01).
  S01's accept does the same when the accepting user's profile is already approved. The stamp is
  never moved, so delete-and-recreate or a later approval cannot extend the window.
- **Retention clock from revocation (Q7).** Cleanup stamps `mentorRoleLostAt` the first time it
  finds an owner without `mentor`, clears it when the role is back, and deletes 90 days after the
  stamp.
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
| `app/src/server/mentor-profile/` | `mentor-profile-service.ts`, `stack-tags.ts` (values + display labels), `profile-input.ts` (zod schema shared by action and tests), constant `PROFILE_RETENTION_DAYS = 90` |
| `app/src/server/access/` | `policies/mentor-profile.ts`; `permissions.ts`: `mentor.profile.review` → operator; `audit-log.ts`: four actions + retention |
| `app/src/app/(frontend)/mentor/` | `page.tsx` (profile card replaces E01's placeholder copy); `profile/page.tsx`, `profile/actions.ts`, `profile/_components/` |
| `app/src/app/(frontend)/mentors/[profileId]/` | `page.tsx` (public, `generateMetadata` with `robots: { index: false }`) |
| `app/src/cli/auth-cleanup.ts` | one more retention rule (stamp, clear, delete) |
| `app/src/cli/mentor-profile.ts` + `package.json` script `mentor:profile` | `pending` and `approve --id <uuid> --version <iso>` |

No new dependencies, env vars, Route Handlers or navigation items. One new permission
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
- `save(actor, input)`: validated input (below). Lock User, insert or update the actor's profile,
  set `publishedAt = clock.now()` when it was null, clear `mentorRoleLostAt` (the actor holds
  `mentor`), and audit `mentor_profile.published` on the null → set transition only. Returns
  `{ profileId, status }` (`awaiting_approval` or `public`).
- `listPending()` (CLI): profiles with `publishedAt` set and `approvedAt` null, oldest first, with
  owner email, `publishedAt`, `version` (= `updatedAt` as ISO 8601 with milliseconds) and preview URL.
- `approve(by, profileId, version)` (CLI; `by = { kind: "cli", osUser }`): lock the owner's
  latest accepted invitation without a window start (if any), then the owner's User row, then the
  profile. This is the same invitation → User order as S01's accept and #32's deletion. Unknown id → `NotFoundError`. Not awaiting approval (unpublished or
  already approved) → `ConflictError("not_awaiting_approval")`. `updatedAt` ≠ `version` →
  `ConflictError("profile_changed")` ("The profile changed after you reviewed it. Review it again.").
  Otherwise set `approvedAt = clock.now()`; if an invitation was locked, set its
  `publishWindowStartedAt` to the same time; audit `mentor_profile.approved` (with the invitation
  id in `data` when a window started, ids only). One transaction: a failure leaves neither stamp.
  The owner's role is not checked: visibility already requires it.
- `unpublish(actor)`: lock User. No profile or already unpublished → success, no audit
  (idempotent). Otherwise set `publishedAt = null` and audit `.unpublished`.
- `delete(actor)`: lock User. No profile → success, no audit. Otherwise delete the row and audit
  `.deleted` (subject = the deleted profile id).
- `findPublic(profileId, actor)`: load the profile joined with the owner's `mentor` role, then
  `assertCan(mentorProfilePolicy, actor, "read", profile)`. Returns the display fields and a
  `preview` value: `null` (public), `{ as: "owner", reason }` or `{ as: "operator", approveCommand }`.
- `isPublic(profile)`: `publishedAt != null && approvedAt != null && ownerHasMentorRole`. Only this single-profile form
  ships. E03-S01 adds the list (SQL) form next to it, with a test that both forms agree.

The guard checks `mentor.workspace` before the handler runs. A role revoked between the guard and
the commit still lets the save land, but the page stays hidden because `isPublic` needs the role.
No re-check under the lock is needed.

**`mentorProfile` policy:** `read` is allowed when `isPublic`; when the actor owns the profile
(owner preview: unpublished, awaiting approval, or after losing the role); or when the actor has
`mentor.profile.review` and the profile is awaiting approval (operator preview for the review). There are no other actions:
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
  - Erasure on request: the owner deletes the profile (immediate hard delete), also after losing
    the role, from the owner preview. A user deletion
    (#32) cascades.
  - Retention after leaving the role (Q7, 90 days from revocation). Each `auth:cleanup` run:
    1. **stamps** `mentorRoleLostAt = now` on profiles with a null stamp whose owner holds no
       `mentor` role;
    2. **clears** the stamp on profiles whose owner holds `mentor` again;
    3. **deletes** profiles whose stamp is **more than** 90 days old (exactly 90 days is kept). Each
       delete batch first locks the owners' User rows (`FOR UPDATE SKIP LOCKED`), re-checks the role
       under the lock, and only then deletes, so a concurrent re-grant cannot lose to cleanup;
       skipped rows are retried the next day.

    Each step processes at most E01's 10 × 1,000 rows per run, reports counts only, and running it
    again is safe. Because the stamp is taken at the first daily run after the revoke, deletion
    happens 90–91 days after revocation and never earlier. Missed runs delay it, which is an
    erasure failure under E01's alerting, not an extension of the policy. A role lost and regained
    between two runs is never stamped. An unpublished profile of a
    current mentor is kept while they remain a mentor. It is theirs to edit or delete.
  - Audit `data` is empty. `subjectId` is the profile id and the actor is the owner's user id, the
    same identifiability E01 accepts and #32 resolves. Nothing from the profile text reaches logs
    or audit.
  - `approvedAt` and `mentorRoleLostAt` are timestamps about the mentor and are erased with the row.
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
that it is null unless `acceptedAt` is set and not earlier than `acceptedAt`. It is not personal
data in itself and follows the row's existing retention (kept with the anonymized D18 history).
Publish-by is derived: `publishWindowStartedAt + 14 days`, or "not started". The D18 miss (Q12)
is derived too. With D = the acceptance date (UTC), an acceptor is a miss when the window is null
and today (UTC) ≥ D + 14, or when the window's start date (UTC) ≥ D + 14. Calendar dates, as in S01;
the Q12 row's wording refers to this rule.

`User`, `UserRole`, `AuthIdentity` and `AuditEvent` are E01 entities, specified but not yet in
code. `UserRole` is read (visibility) and `AuthIdentity` is read (link suggestion); neither is
written. One migration adds the table and the S01 column.

## 📝 API Contracts

| Entry | Access | Input (zod) | Result |
|---|---|---|---|
| `saveMentorProfileAction` | `mentor.workspace` | `displayName`, `publicWorkUrl`, `stackTags[]`, `description` | redirect `/mentor/profile?saved=1` / `fail(validation_error)` |
| `mentor:profile -- pending` (CLI) | operator shell (as E01 `user:role`) | — | exit 0; one line per awaiting profile: id, owner email, published at, version, preview URL; "No profiles awaiting approval" when empty |
| `mentor:profile -- approve --id <uuid> --version <iso>` (CLI) | operator shell | uuid, ISO timestamp | exit 0 "Approved; the page is public while the owner holds mentor"; exit 1 for invalid arguments, unknown id, `not_awaiting_approval`, `profile_changed`, or a database error |
| `unpublishMentorProfileAction` | `account.self` (owner = actor) | — | redirect to the page it came from (`/mentor/profile` or the owner preview) |
| `deleteMentorProfileAction` | `account.self` (owner = actor) | `confirm` = `"delete"` (checkbox) | redirect `/mentor` / `fail(validation_error)` when not confirmed |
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

All three screens are **frontend** (Tailwind utilities, E01 form primitives). No backend screen:
approval is a CLI.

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
| `/backend/invitations` row | publish-by date with days left | publish-by date with days left once started; otherwise "Window not started: accepted N days ago" with the reason (no profile / awaiting approval). From 14 days after acceptance without a window, or with a window started after that, the row shows "Not published for D18: no approved profile within 14 days" (Q12) |
| Batch summary | acceptors whose publish-by date has passed | "Not published / past deadline" = acceptors whose started window has passed **plus** Q12's D18 misses; a separate "Window not started, within 14 days of acceptance" count for those still in time |
| Message template | "…within two weeks of accepting" | "…within two weeks of your profile's approval" |
| S01 Delta "Every invitation asks for a bookable session within two weeks" | acceptance-based scenarios | MODIFIED below |

Unchanged in S01: batches, caps, links, binding, expiry, acceptance, retention, the release gate.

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
(404), except to the owner and, for a profile awaiting approval, to operators.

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
  second run changes nothing; output contains counts only

##### Scenario: Mistaken revoke undone
- WHEN a mentor whose profile was last edited a year ago is revoked, cleanup runs, and the role is
  re-granted 30 days later
- THEN the profile was never deleted, is public again on the next request, and the next cleanup
  clears its stamp

##### Scenario: User deletion
- WHEN the owner's `User` row is deleted (#32)
- THEN the profile row is deleted by the FK cascade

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
- WHEN the publish-by date passes (E2E: `publish_window_started_at` back-dated 15 days)
- THEN the batch summary counts the mentor as not published / past the deadline, and the mentor
  keeps their role

##### Scenario: No window 14 days after acceptance
- WHEN a mentor accepted on UTC date D has no approved profile on D + 13 and on D + 14 (E2E:
  `accepted_at` back-dated)
- THEN on D + 13 they are counted as "window not started, within 14 days"; on D + 14 they are
  counted as not published, and their row says "Not published for D18: no approved profile within
  14 days" with the reason (no profile or awaiting approval)
- WHEN a founder approves their profile on D + 20
- THEN the mentor sees "Publish a bookable session by D + 34 (UTC)", and the batch summary still
  counts them as not published for D18

##### Scenario: Approval rolls back
- WHEN the approval transaction fails after stamping the window (audit insert rejected)
- THEN neither `approvedAt` nor `publishWindowStartedAt` is set, and the CLI exits 1

Frozen by: `packages/e2e/tests/invitations.e2e.ts` (S01's "Ask and deadline" and "Deadline
passes" cases) and S01's unit tests for the invite page, the `/mentor` line and the batch summary.

## 📝 Edge Cases & Failure Scenarios

| Case | Behavior |
|---|---|
| Mentor deletes in one tab while editing in another, then saves | The save creates a new profile with a new id and URL. The old link stays 404. This is intended: deletion kills the address. |
| Save races with the CLI revoking `mentor` | Both lock the User row. If the save commits first, the page is hidden on the next request. If the revoke commits first, the save still lands, because the guard ran before the revoke, and the page stays hidden. No page is public without the role. |
| Mentor re-granted after revoke | Within 90 days of the revoke the profile reappears unchanged, still published and approved, and the next cleanup clears the stamp. After that it is gone, and a new profile needs approval again. |
| Mentor never submits a profile, or it is never approved | The window never starts. From 14 days after acceptance the mentor counts as not published for D18 (Q12), shown with the reason. |
| Mentor submits early but the founders approve after 14 days | Also a D18 miss: the rule counts any acceptor without a started window at 14 days, whatever the cause. The row shows "awaiting approval", so the founders can see it was their delay, and `pending` lists each profile's publish time. Founders approve within days to avoid it. |
| Mentor granted `mentor` by the CLI (no invitation) | No publish window and no line on `/mentor`; approval stamps nothing. |
| Two accepted invitations for one user (re-invited after a revoke) | Approval stamps only the latest accepted one without a window. If the profile is still approved at the re-acceptance, S01's accept stamps it at acceptance. |
| Founder approves while the mentor saves | Both lock the owner's User row. If the save commits first, `updatedAt` changes and approval fails with `profile_changed`. If the approval commits first, the save is a normal post-approval edit and goes live immediately. The founder never approves content they have not seen. |
| Mentor unpublishes while awaiting approval | No longer pending; `approve` exits 1 `not_awaiting_approval`. Re-publishing puts it back in the queue. |
| Founder does not approve (content unsuitable) | No reject command. The founder tells the mentor directly; the mentor edits (new version) or the founder revokes `mentor` (R18 log). An unapproved profile is never public. |
| Approval for a profile whose owner lost `mentor` | Allowed (it approves content); the page stays hidden until the role is back. |
| Former mentor wants their data gone now | The owner preview offers "Delete profile" (`account.self`); no wait for cleanup. |
| GitHub login renamed after the suggestion was saved | The saved link is the mentor's own data and is not rewritten. A new suggestion appears only when no profile exists. |
| `githubLogin` missing (identity row without a login) | No suggestion; the field is empty. |
| Description with an email or phone number | Allowed. It is the mentor's chosen public text, under the consent note. |
| Phishing or abusive link or text | Caught at first approval (Q6). After approval, edits are not reviewed: the founders revoke `mentor` with the CLI and log it (R18), and the page hides on the next request. |
| Very long words or RTL/emoji in the name | Length limits apply; CSS `break-words` keeps the layout. No other normalization. |
| A crafted request with more than four tags or duplicates | Deduplicated, then validated: 1–4 distinct known tags or `validation_error`. |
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
  S03 must define "bookable" as `isPublic` plus prices plus an open slot, and must decide what
  unpublishing does to existing slots and bookings. That is recorded here as a constraint for
  S03, not designed.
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
  founders run `pending` regularly. This changes a merged spec (S01) and an active rule (R17/D18), recorded in D31 and
  the `Supersedes:` line.
- **Edits after approval are not reviewed (Q6):** a mentor can change an approved page to
  something unsuitable. Accepted per the product owner; takedown is the role revoke. R18's "more
  than one manual action a day for a week" trigger applies to approvals and takedowns.
- **Account name vs. display name:** the header still shows E01's `User.name`, while the page
  shows `displayName`. The two may differ, and that is intended.
- Q1–Q12 were decided by the product owner. No repository rule is violated: E01 primitives
  only, no new dependency, no new env var, the frontend uses Tailwind utilities only.

## 📝 Decisions in play

- **R04/N02**: implemented. A required public-work link and a plain description; no ratings
  anywhere (AC3).
- **R16/D24**: implemented as a fixed four-value tag enum with a database check.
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
  release gate means batch 1 is not sent before this ships, so no such rows are expected. E01/S01 tables, exports, guards, scripts and env
  vars are untouched. The new service registration, policy and audit actions are additive.
- Verify migrate/down/migrate on a throwaway PostgreSQL with E01 applied: the table and checks
  disappear and return; E01 data survives. Once profiles exist, the rollback is a forward
  corrective migration, because a down migration would erase mentors' pages.
- `auth:cleanup` keeps its arguments, exit codes, batch limits and output contract; it reports
  three more counts (stamped, cleared, deleted). `BACKWARD_COMPATIBILITY.md` §2 gains
  `/mentor/profile` and `/mentors/[profileId]`; §3 gains `mentor_profile`; §5 gains
  `npm run mentor:profile` (`pending`, `approve --id --version`).

## 📋 Phasing

Starts after E01 Phase 4 and E02-S01 are merged. **One implementation PR** with three committed checkpoints and
one journal `.ai/runs/<start-date>-mentor-profile-impl.md`.

1. **Phase 1 – Mentor edits and publishes; founder approves.** Entity, service, policy, editor,
   `/mentor` card, approval CLI. Leaves the app working: profiles can be saved and approved, but no
   public page exists yet (the card's "View page" link is added in Phase 2).
2. **Phase 2 – Public page.** `/mentors/[profileId]` with owner and operator previews. Leaves the
   app working: approved profiles are public; S01's publish-by still runs from acceptance.
3. **Phase 3 – Publish window, retention and wrap-up.** Characterize S01's publish-by behavior,
   move the window start to approval (Q11) with the S01 changes, cleanup rule, docs, archive.
   Closes #16.

## 📋 Implementation Plan

### Phase 1 – Mentor edits and publishes; founder approves
1. **Entity + migration.** `MentorProfile` and `StackTag` (registered in `entities/index.ts`),
   `npm run db:migration:create -- --name mentor-profile`, reviewed SQL (checks, unique `user`,
   cascade FK, nullable `approved_at` and `mentor_role_lost_at`; `mentor_invitation.publish_window_started_at`
   with its check), snapshot. Unit tests for the entity definition. Integration:
   migrate/down/migrate with E01 applied; direct inserts violating each check (tag `golang`,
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
   `profile_changed`, success.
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
   exit 1.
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
   no display name for hidden or unknown ids. AC3 check, used in unit and E2E tests: with a fixture
   description free of these words, the page text outside the description element does not match
   `/rating|review|stars?|★|score|\d+ sessions?/i`, and every rendered tag label is one of the four. E2E
   (extends step 5): before approval an anonymous browser gets 404 and the operator sees the
   preview; after approval the page shows exactly the submitted values (AC1); a later edit shows
   immediately;
   the page has no rating or review text (AC3); unpublish → 404 for an anonymous browser and a
   preview for the owner; re-save → same URL public again; CLI revoke → 404; delete → 404 and a
   new save gets a new URL that awaits approval; a revoked owner deletes the profile from the owner preview. One path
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
   and stickiness after a late approval, with both reasons (no profile, awaiting approval).
   Integration: approval rollback leaves neither stamp; approve and a concurrent idempotent accept
   serialize on the invitation lock without deadlock; E2E accept → save → approve → `/mentor` and
   `/backend/invitations` show approval + 14 days.
9. **Cleanup rule.** `auth:cleanup` stamps, clears and deletes as in Data Model, within E01's batch
   limits. Unit tests: stamp only when the role is missing and the stamp is null; clear on re-grant;
   delete at 91 days after the stamp, keep at 89 and exactly 90; a current mentor untouched for
   200 days is never stamped; a re-grant committed while cleanup waits on the User lock keeps the
   profile. Integration: run the real CLI against the ephemeral database with the Delta fixtures
   (a)–(f) and the mistaken-revoke scenario (back-dating `mentor_role_lost_at`), run it twice;
   delete a `User` and observe the cascade.
10. **Docs.** AGENTS.md "Access & entry points": mentor visibility is `MentorProfileService.isPublic`;
   do not re-derive it; first publication needs `mentor:profile -- approve`, and founders run
   `pending` regularly during a batch; the publish window starts at approval (D31). `BACKWARD_COMPATIBILITY.md` §2/§3/§5 entries. Comment on #32:
   the profile cascades with the user; deletion lock order is invitation → User → profile
   (cascade), consistent with S01; `mentor_profile.*` audit events keep `actorUserId` and the profile
   id for 365 days after deletion. Comment on #17 (E02-S03): "bookable = isPublic (incl. approval)
   + prices + slot", count "published" for D18 from the later of approval and slot publication, and
   the open unpublish question.
11. **Archive the Delta** into `.ai/specs/capabilities/mentor-profile.md` and apply the MODIFIED
   requirement to `.ai/specs/capabilities/mentor-invitations.md` (created by S01's archive step),
   move this spec to `implemented/`, and add lessons for any pitfalls.

Every step passes `npm run lint`, `typecheck`, `build` and `test:coverage` (100 %). Steps 1, 3–9
also run `npm run test:integration`.
