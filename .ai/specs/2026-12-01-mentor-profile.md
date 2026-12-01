# Mentor profile with public work (E02-S02)

Status: draft (2026-12-01; autonomous run: open questions resolved with defaults pending product-owner confirmation; self-review fixes applied)
Issues: #16 (E02-S02), epic #9 (E02)
Source: `.ai/specs/product-brief.md` (R04/N02, R16/D24, R13/D21, R07/D08, R17/D18, D30), `.ai/specs/backlog.md`
Extends: `.ai/specs/2026-11-27-accounts-and-access.md`
Extends: `.ai/specs/2026-12-01-mentor-invitations.md`

## 📝 TLDR

Today a mentor (someone who accepted an E02-S01 invitation, or a founder granted `mentor` through
E01's CLI) lands on E01's empty `/mentor` placeholder. They cannot say who they are, and DevMentor
has no page a mentee could see. **Proposed (future behavior):** in `/mentor/profile` a mentor
enters a public display name, one link to their public work, one to four of the four beachhead
stack tags (TypeScript, React, Python, AI agents) and a plain description, then publishes. Their
page `/mentors/<id>` then shows exactly that, with no rating or review (N02/R04). Publishing
without a public-work link is refused. The mentor can unpublish or delete the profile at any time.
Prices, slots and "bookable" status stay in E02-S03.

## 📝 Open Questions — Resolved assumptions (autonomous defaults)

Written in an unattended run. Each answer is the default the design below uses; confirm or
override it before approval. The defaults favour the smallest reversible surface.

| # | Question | Default chosen | Why | |
|---|---|---|---|---|
| Q1 | What URL does a mentor page have? | `/mentors/<profile uuid>`. No vanity slug in this story; E03-S01 (share link, R13) may add a slug as an **additional** alias. | A uuid route can gain an alias later without breaking sent links. A slug chosen now would fix rename, reserved-word and redirect rules before the share-link story designs them. | ⚠ NEEDS HUMAN CONFIRMATION: the URL becomes a public contract once mentors share it (`BACKWARD_COMPATIBILITY.md` §2). |
| Q2 | Is a published profile public before the mentor is bookable (prices and slots arrive in E02-S03)? | Yes, at its URL, but **unlisted** (no list exists until E03-S01) and served with `robots: noindex`. The page says the mentor is not taking bookings yet. E03-S01 decides indexing and listing. | AC1 requires the page to show the profile. `noindex` keeps personal data out of search engines until the product actually offers sessions. S01's release gate means invitees reach this only once S03 is live. | |
| Q3 | Which name does the page show? | A profile-specific `displayName` (1–100 characters), prefilled from E01's `User.name`. | E01 sets `User.name` once from GitHub (sometimes only the login) and offers no way to edit it. The mentor should publish only what they typed and saw (consent before publication). | |
| Q4 | Which fields does a profile have? | Exactly: display name, **one** public-work URL (`https://` only), 1–4 stack tags from the fixed four, and a plain-text description of 1–1,000 characters. No photo, headline, employer, timezone, languages or extra links. | Matches R04 ("a link to public work and a plain description") and R16 with no uploads, no outbound fetches, and no extra personal data. A timezone belongs with slots (E02-S03). | |
| Q5 | Drafts, or publish-on-save? | No drafts. One form submits **"Save and publish"**, which validates every field. A profile row exists only in a valid state. "Unpublish" hides it and keeps the data. "Delete profile" erases it. Unpublish and delete stay available to the owner after they lose the role (see API Contracts). | This is the smallest state model that satisfies AC2: a profile without a link cannot be published because it cannot be saved at all. Unpublish and delete give the mentor control over a public page with personal data. | |
| Q6 | Do operators review a profile before it goes live? (The mentor-list note says invitations wait for "the first-profile check".) | No review queue in the product. The founders read new pages by hand. Takedown is E01's `npm run user:role -- revoke --role mentor`, which hides the page on the next request; R18 says to log it in the shared operator note. | A queue adds an operator screen, states and notifications for about 20 mentors per batch. It is unclear whether the note's "first-profile check" means a review step or a recruitment decision. | ⚠ NEEDS HUMAN CONFIRMATION: if "first-profile check" means pre-publication review, add a `pending_review` state in a follow-up. |
| Q7 | How long is a profile kept after its owner stops being a mentor? | The page disappears immediately, because visibility requires the `mentor` role. Daily `auth:cleanup` deletes a profile whose owner holds no `mentor` role and whose `updatedAt` is more than 90 days old. That is at most 90 days after the role is lost, plus cleanup delay: a former mentor cannot change the profile, so `updatedAt` stops moving. The owner can delete it themselves at any time, even without the role. A profile is deleted with its user (#32, FK cascade). | It bounds retention with no new column and no change to E01's `RoleService`. Accepted cost: the clock runs from the last edit, not from the revoke, so after a mistaken revoke an old profile may be deleted at the next cleanup and has to be re-entered. Measuring from the revoke would need a new column or business logic reading the audit log. | ⚠ NEEDS HUMAN CONFIRMATION: personal-data retention (GDPR). |
| Q8 | What is audited? | `mentor_profile.published` (first publish and re-publish), `.unpublished` and `.deleted`, with ids only, kept 365 days. Content edits to an already published profile are not audited, and cleanup deletions are counted but not audited, as in E01. | It answers "when did this mentor go live" for the founders' D18 readout without copying personal data into the log. | |
| Q9 | Should this story pre-fill the public-work link from GitHub? | Yes, as a suggestion only: on the first visit the field is pre-filled with `https://github.com/<githubLogin>` from E01's `AuthIdentity`, and nothing is saved until the mentor submits. | "My GitHub is my profile" (mentor interview). Mentors always have GitHub (D30), so the suggestion is free and needs no network call. | |
| Q10 | Split this story into the editor and the public page? | No. Neither ships value alone: AC1 needs both. One spec, one implementation PR with two phases. | Scope-cohesion check (skill rule). | |

## 📝 Dependencies

- ⛔ **Blocked on E01 Phase 4 (Roles and areas)**, like E02-S01: `CurrentActor`, `permissions.ts`
  (`mentor.workspace`), `definePolicy`/`assertCan`, `defineAction`/`definePage`, `AuditLog` +
  `AUDIT_RETENTION`, `Clock`, `auth:cleanup`, the frontend form primitives, `/mentor`, and
  `AuthIdentity.githubLogin`. E01 is approved but not implemented (see Prior spec drift).
- **E02-S01 is not a code dependency.** Profile code needs only the `mentor` role, which E01's CLI
  can grant in tests. The backlog edge (#16 depends on #15) is a product order, not a build order.
  Whichever of S01/S02 merges second keeps both additions on `/mentor`: S01's publish-by line and
  S02's profile card.
- **E02-S01 release gate (its grilling Q9):** the founders send batch 1 only once E02-S02 and
  E02-S03 are live. This story is half of that gate. It adds no gate of its own.
- **Unblocks E02-S03 (#17)**, which must treat "published profile" (below) as a precondition of
  "bookable". It also unblocks E03-S01 (#19), which reuses the visibility predicate for the list
  and may add a share-link alias.
- `domain-foundation` (E01 follow-up) is not needed: no money, settings or lifecycle helper.

## 📝 Problem Statement

- **#16 acceptance criteria:**
  1. Given an invited mentor, when they save a profile with a public-work link, tags and
     description, then it shows on their mentor page. The design holds for any `mentor` holder;
     "invited" is how the role is obtained (S01), not a separate check. Tests use E01's CLI grant;
     if S01 has merged first, step 5's E2E adds one path through invitation acceptance.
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

**A mentor-owned profile, published by the mentor and visible only while they are a mentor.**

- **Visibility predicate (one definition, reused later).** A profile is *public* when
  `publishedAt` is set **and** its user currently holds `mentor`. It lives in one service method,
  so E03-S01's list and E02-S03's "bookable" check reuse it rather than re-deriving it. Revoking
  `mentor` (E01 CLI) hides the page on the next request with no profile write.
- **Save is publish (Q5).** `Save and publish` validates all fields, upserts the profile and sets
  `publishedAt` if it was null. Saving an already published profile updates it in place and keeps
  `publishedAt`. `Unpublish` clears `publishedAt`. `Delete profile` removes the row, so a later
  profile gets a new id and URL and the old link stays dead.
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
| Owner preview on the public page | `CurrentActor.get()` resolved explicitly on a public page (E01's `/sign-in` pattern, also S01's `/invite`) |
| Audit + retention | `AuditLog.record`, three new `AuditAction`s in `AUDIT_RETENTION` |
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
  acts["save / unpublish / delete\n(defineAction, mentor.workspace)"]:::new
  pub["/mentors/[profileId]\n(definePage, public)"]:::new
  svc["MentorProfileService (scoped)"]:::new
  pol["mentorProfile policy"]:::new
  audit["AuditLog"]:::e01
  cleanup["auth:cleanup"]:::e01
  s03["E02-S03 bookable / E03-S01 list"]:::later
  ws --> svc
  edit --> svc
  acts --> svc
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
| `app/src/server/access/` | `policies/mentor-profile.ts`; `audit-log.ts`: three actions + retention |
| `app/src/app/(frontend)/mentor/` | `page.tsx` (profile card replaces E01's placeholder copy); `profile/page.tsx`, `profile/actions.ts`, `profile/_components/` |
| `app/src/app/(frontend)/mentors/[profileId]/` | `page.tsx` (public, `generateMetadata` with `robots: { index: false }`) |
| `app/src/cli/auth-cleanup.ts` | one more retention rule |

No new dependencies, env vars, Route Handlers, permissions or navigation items. "Mentor workspace"
already links to `/mentor`.

**MentorProfileService** (scoped; `Pick<Cradle, "em" | "clock" | "auditLog">`). Each mutating
method owns one short explicit transaction on the request `em` (E01 transaction boundary). It
first locks the actor's `User` row (`FOR UPDATE`), the same row E01's `RoleService` and the #32
deletion lock, so concurrent saves, unpublish/delete and role changes serialize. Lock order is
User row → profile row. No path locks them in reverse, and S01's invitation → User order does not
involve profiles.

- `getOwn(actor)`: the actor's profile or `null`, plus a `suggestedPublicWorkUrl` from
  `githubLogin` when no profile exists.
- `save(actor, input)`: validated input (below). Lock User, insert or update the actor's profile,
  set `publishedAt = clock.now()` when it was null, and audit `mentor_profile.published` on that
  transition only. Returns `{ profileId }`.
- `unpublish(actor)`: lock User. No profile or already unpublished → success, no audit
  (idempotent). Otherwise set `publishedAt = null` and audit `.unpublished`.
- `delete(actor)`: lock User. No profile → success, no audit. Otherwise delete the row and audit
  `.deleted` (subject = the deleted profile id).
- `findPublic(profileId, actor)`: load the profile joined with the owner's `mentor` role, then
  `assertCan(mentorProfilePolicy, actor, "read", profile)`. Returns the display fields and an
  `isOwnerPreview` flag.
- `isPublic(profile)`: `publishedAt != null && ownerHasMentorRole`. Only this single-profile form
  ships. E03-S01 adds the list (SQL) form next to it, with a test that both forms agree.

The guard checks `mentor.workspace` before the handler runs. A role revoked between the guard and
the commit still lets the save land, but the page stays hidden because `isPublic` needs the role.
No re-check under the lock is needed.

**`mentorProfile` policy:** `read` is allowed when `isPublic`, or when the actor owns the profile
(owner preview of an unpublished profile, or after losing the role). There are no other actions:
mutations are keyed by `actor.userId` and never by a resource id. `save` needs `mentor.workspace`.
`unpublish` and `delete` need only `account.self` (every signed-in user), so a former mentor can
still erase their own hidden profile (GDPR); for a user without a profile they are no-ops. Operators get no extra read.
They look at public pages like anyone else.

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
| `MentorProfile` (`mentor_profile`) | `...baseProperties`, `user` → User, `displayName` text, `publicWorkUrl` text, `stackTags` `text[] not null` (values from `StackTag`; not a native PostgreSQL enum, so the `<@` check type-checks), `description` text, `publishedAt` datetime? | unique `user`; FK `user` **on delete cascade**. Checks: `char_length(display_name)` 1–100; `char_length(public_work_url)` ≤ 2048 and `public_work_url like 'https://%'`; `cardinality(stack_tags)` 1–4 and `stack_tags <@ array['typescript','react','python','ai-agents']`; `char_length(description)` 1–1000. No extra index: about 100 rows in 1.0. |

- `StackTag` is a TypeScript union with display labels in `stack-tags.ts`. Changing the set needs
  a superseding R16 record, a migration replacing the check, and a decision on existing rows. That
  path is deliberately hard (AC3).
- Status is derived: no row → *not created*; `publishedAt` null → *unpublished*; set and owner is
  mentor → *public*; set and owner is not mentor → *hidden* (shown to the owner as "Hidden: you no
  longer hold the mentor role").
- No GIN index on `stackTags` yet. E03-S01 adds whatever its list query needs.
- **Sensitive data and retention.** Every field is personal data that the mentor chose to publish.
  - Erasure on request: the owner deletes the profile (immediate hard delete), also after losing
    the role, from the owner preview. A user deletion
    (#32) cascades.
  - Retention after leaving the role (Q7): `auth:cleanup` deletes rows whose user holds no
    `mentor` role and whose `updatedAt` is **more than** 90 days old (exactly 90 days is kept). Each batch
    first locks the owners' User rows (`FOR UPDATE SKIP LOCKED`), re-checks the role under the lock,
    and only then deletes, so a concurrent re-grant cannot lose to cleanup; skipped rows are retried
    the next day. It deletes at most E01's 10 × 1,000
    rows per run, reports counts only, and running it again is safe. An unpublished profile of a
    current mentor is kept while they remain a mentor. It is theirs to edit or delete.
  - Audit `data` is empty. `subjectId` is the profile id and the actor is the owner's user id, the
    same identifiability E01 accepts and #32 resolves. Nothing from the profile text reaches logs
    or audit.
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
    entity_2 -->|"1-0..1 (cascade)"| entity_1
    entity_2 -->|1-n| entity_3
    entity_2 -->|1-n| entity_4
    entity_1 -.->|"1-n (soft, subjectId)"| entity_5
```

`User`, `UserRole`, `AuthIdentity` and `AuditEvent` are E01 entities, specified but not yet in
code. `UserRole` is read (visibility) and `AuthIdentity` is read (link suggestion); neither is
written. One migration adds the table.

## 📝 API Contracts

| Entry | Access | Input (zod) | Result |
|---|---|---|---|
| `saveMentorProfileAction` | `mentor.workspace` | `displayName`, `publicWorkUrl`, `stackTags[]`, `description` | redirect `/mentor/profile?published=1` / `fail(validation_error)` |
| `unpublishMentorProfileAction` | `account.self` (owner = actor) | — | redirect to the page it came from (`/mentor/profile` or the owner preview) |
| `deleteMentorProfileAction` | `account.self` (owner = actor) | `confirm` = `"delete"` (checkbox) | redirect `/mentor` / `fail(validation_error)` when not confirmed |
| `/mentor` | `mentor.workspace` | — | page (profile card) |
| `/mentor/profile` | `mentor.workspace`, `returnTo: "/mentor/profile"` | `?published=1` (display only) | page |
| `/mentors/[profileId]` | public | `profileId` uuid path segment | page; malformed, unknown or hidden → `notFound()` (404) |

- All three actions also return E01's generic `unauthorized` / `forbidden` / `internal_error`.
  Nothing else is client-visible.
- New `AuditAction`s and `AUDIT_RETENTION` entries:

  | Action | Subject | Retention |
  |---|---|---|
  | `mentor_profile.published` | profile | 365 days |
  | `mentor_profile.unpublished` | profile | 365 days |
  | `mentor_profile.deleted` | profile | 365 days |

## 📝 UI/UX

All three screens are **frontend** (Tailwind utilities, E01 form primitives). No backend screen.

**`/mentor`** (replaces E01's "Profile, prices and slots come next"):
- S01's line "Publish a bookable session by <date> (UTC)" when the mentor has an accepted
  invitation (kept as is).
- A profile card:
  - no profile: "Create your public profile" → `/mentor/profile`;
  - unpublished: "Your profile is not public" with "Edit and publish";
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
  address. People can copy what they see; deleting your profile removes the page, not copies."
- Buttons: "Save and publish" (always). When a profile exists: "Unpublish" (if published) and
  "Delete profile" behind a confirmation checkbox "I understand this deletes my profile and its
  address".
- After saving: `FormMessage` "Published." plus a "View page" link (the link arrives with Phase 2).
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
  *hidden* (no mentor role): no editor link, which would be 403; instead "Delete profile" with the
  same confirmation checkbox, so a former mentor can erase their data themselves.
- Metadata: title via `title.absolute`, "<displayName> · DevMentor mentor" (lesson
  `next-title-template-scope`); `robots: { index: false, follow: false }`. `generateMetadata` and
  the page both call the same `findPublic(profileId, actor)`, memoized per request with React
  `cache`, so a hidden or unknown profile never puts its name into `<title>`; both `notFound()`.
- The link text is the stored `url.host` (punycode) plus the percent-encoded `pathname`, never
  decoded Unicode, so homograph or bidi tricks cannot disguise the visible destination.
- No Open Graph image, share button or copy link (share link = E03-S01).

## 📝 Delta

### Capability: mentor-profile

#### ADDED Requirement: A mentor publishes a profile with public work
The system SHALL let a user holding `mentor` save a profile with a display name, one https
public-work link, one to four beachhead stack tags and a plain description. Saving publishes it
at `/mentors/<profileId>`.

##### Scenario: Save and publish
- WHEN a mentor submits a display name, `https://github.com/jane`, tags TypeScript and React, and
  a description
- THEN `/mentors/<profileId>` shows exactly those values, and `mentor_profile.published` is recorded

##### Scenario: Edit a published profile
- WHEN the mentor changes the description and saves again
- THEN the page shows the new description, the profile id and URL are unchanged, and no second
  `mentor_profile.published` is recorded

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
`mentor`, and SHALL otherwise answer exactly as for an unknown id (404), except to the owner.

##### Scenario: Unpublish
- WHEN the mentor unpublishes
- THEN the page returns 404 to everyone else, shows the owner a "not public" preview, and
  `mentor_profile.unpublished` is recorded; saving again re-publishes at the same URL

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
daily cleanup once the owner holds no `mentor` role and the profile has not changed for more than
90 days. The owner SHALL be able to delete it even after losing the role.

##### Scenario: Mentor deletes the profile
- WHEN the mentor confirms "Delete profile"
- THEN the row is gone, the old URL returns 404, `mentor_profile.deleted` is recorded with no
  profile text, and a later save creates a new id and URL

##### Scenario: Former mentor deletes their hidden profile
- WHEN the owner's `mentor` role has been revoked and they confirm "Delete profile" on the owner
  preview
- THEN the row is gone without waiting for cleanup, and `mentor_profile.deleted` is recorded

##### Scenario: Cleanup after leaving the role
- WHEN `auth:cleanup` runs over profiles of (a) a current mentor untouched for 200 days, (b) a
  former mentor updated 91 days ago, (c) a former mentor updated exactly 90 days ago, and (d) a
  former mentor updated 89 days ago
- THEN only (b) is deleted; a second run changes nothing; output contains counts only

##### Scenario: User deletion
- WHEN the owner's `User` row is deleted (#32)
- THEN the profile row is deleted by the FK cascade

## 📝 Edge Cases & Failure Scenarios

| Case | Behavior |
|---|---|
| Mentor deletes in one tab while editing in another, then saves | The save creates a new profile with a new id and URL. The old link stays 404. This is intended: deletion kills the address. |
| Save races with the CLI revoking `mentor` | Both lock the User row. If the save commits first, the page is hidden on the next request. If the revoke commits first, the save still lands, because the guard ran before the revoke, and the page stays hidden. No page is public without the role. |
| Mentor re-granted after revoke | If cleanup has not deleted it (last edit within 90 days), the profile reappears unchanged and still published. Otherwise it is gone, possibly the day after the revoke, and they create a new one (accepted cost of Q7). |
| Former mentor wants their data gone now | The owner preview offers "Delete profile" (`account.self`); no wait for cleanup. |
| GitHub login renamed after the suggestion was saved | The saved link is the mentor's own data and is not rewritten. A new suggestion appears only when no profile exists. |
| `githubLogin` missing (identity row without a login) | No suggestion; the field is empty. |
| Description with an email or phone number | Allowed. It is the mentor's chosen public text, under the consent note. |
| Phishing or abusive link or text | No automated check (Q6). The founders revoke `mentor` with the CLI and log it (R18). The page hides on the next request. |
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
- **No moderation (Q6):** a bad page stays up until a founder notices it. With batches of 20
  hand-picked people this is accepted for 1.0. R18's "more than one manual action a day for a week"
  trigger applies to takedowns too.
- **Account name vs. display name:** the header still shows E01's `User.name`, while the page
  shows `displayName`. The two may differ, and that is intended.
- Product direction calls (Q1, Q6, Q7) are flagged ⚠. No repository rule is violated: E01 primitives
  only, no new dependency, no new env var, the frontend uses Tailwind utilities only.

## 📝 Decisions in play

- **R04/N02**: implemented. A required public-work link and a plain description; no ratings
  anywhere (AC3).
- **R16/D24**: implemented as a fixed four-value tag enum with a database check.
  `decisions/D24-beachhead.md` is missing (#33).
- **R13/D21**: not implemented here. This story provides the page and tags that the list and
  share link (E03-S01) build on, without listing or slugs.
- **R07/D08, D30**: respected. Only `mentor` holders, all GitHub-verified, can publish.
- **R17/D18**: unchanged. This story is half of S01's release gate (Q9).
- **R18/D19**: operator takedown is a manual CLI action logged in the shared note (Q6).
- **D26** (third-party code) does not apply: no session content here.
- Nothing is superseded. Approver for every default above: the product owner (lesson
  `product-owner-approves-decisions`).

## 📝 Migration & Backward Compatibility

- One forward migration adds `mentor_profile` with its checks, the unique `user` and the
  cascade FK, plus the snapshot. It is additive. E01/S01 tables, exports, guards, scripts and env
  vars are untouched. The new service registration, policy and audit actions are additive.
- Verify migrate/down/migrate on a throwaway PostgreSQL with E01 applied: the table and checks
  disappear and return; E01 data survives. Once profiles exist, the rollback is a forward
  corrective migration, because a down migration would erase mentors' pages.
- `auth:cleanup` keeps its arguments, exit codes, batch limits and output contract; it reports
  one more count. `BACKWARD_COMPATIBILITY.md` §2 gains `/mentor/profile` and `/mentors/[profileId]`;
  §3 gains `mentor_profile`.

## 📋 Phasing

Starts after E01 Phase 4 is merged. **One implementation PR** with two committed checkpoints and
one journal `.ai/runs/<start-date>-mentor-profile-impl.md`.

1. **Phase 1 – Mentor edits and publishes.** Entity, service, policy, editor, `/mentor` card.
   Leaves the app working: profiles can be saved, but no public page exists yet (the card's
   "View page" link is added in Phase 2).
2. **Phase 2 – Public page and retention.** `/mentors/[profileId]`, owner preview, cleanup rule,
   docs, archive. Closes #16.

## 📋 Implementation Plan

### Phase 1 – Mentor edits and publishes
1. **Entity + migration.** `MentorProfile` and `StackTag` (registered in `entities/index.ts`),
   `npm run db:migration:create -- --name mentor-profile`, reviewed SQL (checks, unique `user`,
   cascade FK, `updated_at` index), snapshot. Unit tests for the entity definition. Integration:
   migrate/down/migrate with E01 applied; direct inserts violating each check (tag `golang`,
   five tags, empty array, `http://` link, 1,001-character description) are rejected.
2. **Input schema, tags, policy, audit.** `profile-input.ts` with every rule and message from the
   table, `stack-tags.ts`, `policies/mentor-profile.ts`, three `AuditAction`s with retention
   (typecheck forces them). Unit tests: each valid and invalid case in the Delta (empty, `http:`,
   `javascript:`, userinfo, IP literal, 2,049 characters; tag dedupe, order, unknown, zero, five;
   name and description limits, control characters, `\r\n`); policy allows public and owner,
   denies others.
3. **`MentorProfileService`** registered `.scoped()` in `Cradle`: `getOwn` (with suggestion),
   `save`, `unpublish`, `delete`, `isPublic`. Unit tests with `fixedClock` and a recording EM:
   User lock before profile access, `publishedAt` set only on the null → set transition, audit
   only on transitions, idempotent unpublish/delete, audit `data` free of profile text.
   Integration (real PostgreSQL, black-box, as in E01/S01): two concurrent first saves give one
   row and one `published` event. Mechanism, as in E01/S01: the test holds `SELECT … FOR UPDATE` on
   the mentor's `user` row from its own `pg` connection, submits the form from two tabs of the same
   agent-browser session, then releases the lock; an audit failure (SQL fixture rejecting the
   `mentor_profile.published` insert) rolls back the profile write.
4. **Editor and `/mentor` card.** `/mentor/profile` page, actions and `_components/`; `/mentor`
   card states (keeping S01's publish-by line if present). Unit tests (jsdom): prefill from
   `User.name` and the GitHub suggestion only without a profile, field errors with values kept,
   the AC2 empty-link error, the consent note, the delete confirmation, the card states. E2E
   `mentor-profile.e2e.ts`: a mentor (fake GitHub + CLI grant) saves a profile and sees
   "Published"; an empty link shows the field error and the `mentor_profile` table stays empty;
   a mentee gets 403 on `/mentor/profile`. `pageErrors()` empty.

### Phase 2 – Public page and retention
5. **`/mentors/[profileId]` + `findPublic`.** Public `definePage`, `connection()`,
   `generateMetadata` (absolute title, noindex). Unit tests: each visibility state (public,
   unpublished, hidden after revoke, unknown, malformed → `notFound()`), owner preview banner and
   reason, plain-text rendering (a description containing `<script>` and a URL renders as text, no
   anchor), link `rel`/`target` and punycode link text, robots metadata, and `generateMetadata` giving
   no display name for hidden or unknown ids. AC3 check, used in unit and E2E tests: with a fixture
   description free of these words, the page text outside the description element does not match
   `/rating|review|stars?|★|score|\d+ sessions?/i`, and every rendered tag label is one of the four. E2E
   (extends step 4): the saved profile shows on its page with exactly the submitted values (AC1);
   the page has no rating or review text (AC3); unpublish → 404 for an anonymous browser and a
   preview for the owner; re-save → same URL public again; CLI revoke → 404; delete → 404 and a
   new save gets a new URL; a revoked owner deletes the profile from the owner preview. If S01 is
   merged: accept an invitation → save → view, and `/mentor` still shows S01's publish-by line.
6. **Cleanup rule.** `auth:cleanup` deletes former-mentor profiles older than 90 days since
   `updatedAt`, within E01's batch limits. Unit tests at 89 and 90 days (kept) and 91 days
   (deleted), and with a current mentor at 200 days; a re-grant committed while cleanup waits on
   the User lock keeps the profile. Integration: run the real CLI against the ephemeral database with the three
   Delta fixtures and run it twice; delete a `User` and observe the cascade.
7. **Docs.** AGENTS.md "Access & entry points": mentor visibility is `MentorProfileService.isPublic`;
   do not re-derive it. `BACKWARD_COMPATIBILITY.md` §2/§3 entries. Comment on #32: deletion lock order is invitation → User → profile (cascade), consistent with S01;
   `mentor_profile.*` audit events keep `actorUserId` and the profile id for 365 days after deletion; the profile
   cascades with the user; lock order User → profile; audit `subjectId` is a profile id. Comment
   on #17 (E02-S03): the "bookable = isPublic + prices + slot" constraint and the open unpublish
   question.
8. **Archive the Delta** into `.ai/specs/capabilities/mentor-profile.md`, move this spec to
   `implemented/`, and add lessons for any pitfalls.

Every step passes `npm run lint`, `typecheck`, `build` and `test:coverage` (100 %). Steps 1 and 3–6
also run `npm run test:integration`.
