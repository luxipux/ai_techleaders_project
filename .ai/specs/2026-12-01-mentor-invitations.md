# Mentor invitations in batches of 20 (E02-S01)

Status: draft (2026-12-01; gate answers Q1a, Q2b, Q3a, Q4a, Q5a, Q6a from the product owner; review findings applied)
Issues: #15 (E02-S01), epic #9 (E02)
Source: `.ai/specs/product-brief.md` (R07/D08, R17/D18, R16/D24, R18/D19, D30), `.ai/specs/backlog.md`
Extends: `.ai/specs/2026-11-27-accounts-and-access.md`

## 📝 TLDR

Today the founders (operators) can make someone a mentor only through E01's
`npm run user:role -- grant --role mentor` CLI, and nothing records who was invited in which batch
or when the D18 two-week window started. **Proposed (future behavior):** in `/backend/invitations`
an operator starts a batch and adds up to 20 invitations, each for a named person and an email.
The app shows each single-use link once, and the operator sends it personally; the app sends no
email. The invited person signs in with the GitHub account whose primary verified email is the
invited one (D30). On acceptance, E01's `RoleService.grant` gives them `mentor`. The invitation asks
them to publish a bookable session within two weeks and shows the date. Without a valid invitation
there is no path to the mentor role in the product (R07).

## 📝 Dependencies

- ⛔ **Blocked on E01 implementation.** `.ai/specs/2026-11-27-accounts-and-access.md` is approved but
  not implemented (see Prior spec drift). This story needs E01 **Phase 4 (Roles and areas)** merged:
  `RoleService`, `CurrentActor`, `permissions.ts`, `defineAction`/`definePage`, `AuditLog` with
  `AUDIT_RETENTION`, `Clock`, `hashToken`, `auth:cleanup`, the GitHub sign-in flow and the `/mentor`
  placeholder. The spec can merge now; Phase 1 below starts only after E01 Phase 4.
- Backlog: depends on E01-S02 (#14). Unblocks E02-S02 (#16), which replaces the `/mentor` placeholder,
  and E02-S03 (#17), which adds "published" and therefore makes the D18 check measurable.
- `domain-foundation` (E01 follow-up, Q6a) is **not** needed: no money, settings or lifecycle helper.

## 📝 Problem Statement

- **#15 acceptance criteria:**
  1. The operator sends an invitation, and the mentor can create an account from it.
  2. Without an invitation, registering as a mentor is refused (negative).
  3. In a batch of 20, each invitation asks the mentor to publish a bookable session within two
     weeks of accepting.
- **Decisions:** R07/D08 (invitation only), R17/D18 (batches of 20, the two-week ask, the
  first-batch check), R18/D19 (founders are the operator), D30 (mentor role requires a
  GitHub-verified email). R16/D24 (beachhead pool) is the operator's choice of whom to invite; the
  product does not check stacks.
- **Evidence:** 50 prospects, none contacted; 29 reachable "with one message" from a founder;
  invitations wait on the invitation text (`research/2026-09-04-mentor-list-note.md`). A03 is
  accepted untested, and the invitation itself is the test (D18). Without a batch record and an
  acceptance date, the founders would have to reconstruct the D18 measurement by hand.

## 📝 Prior spec drift

- `.ai/specs/2026-11-27-accounts-and-access.md`, all sections — **not implemented.** The code has
  only `packages/app/src/server/{container,health}.ts` + `services/`, entity `base.ts`, and a public
  `/backend` (`packages/app/src/app/(backend)/backend/page.tsx`). This spec designs against E01 as
  specified, not against today's code, and does not restate it. If E01's implementation diverges
  (for example `RoleService.grant`'s `by` shape), the implementation follows the shipped E01 and
  records the drift in its journal.
- E01 names only the CLI variant of `grant`'s `by` (`{ kind: "cli", osUser }`). This spec uses the
  signed-in user variant implied by `AuditEvent.actorLabel = "user"`: `{ kind: "user", userId }`.

## 📝 Proposed Solution

**Operator-delivered, email-bound, single-use links.**
- **Q1a, delivery:** the operator creates the invitation, copies the link plus a short message
  template, and sends it themself. The app has no email channel, so D30's review trigger does not
  fire.
- **Q2b, binding:** the invitation carries the invitee's email. Only a signed-in account whose
  verified email equals it can accept. Under E01 that email came from the GitHub primary verified
  email at account creation. A mismatch reuses E01's `github_email_mismatch` code (product-owner
  choice), with an invitation-specific message.
- **Q3a, batches:** a stored `InvitationBatch`. Invitations go into the latest batch, at most 20
  non-revoked ones per batch; a batch may go out with fewer. Starting batch N+1 closes batch N to new
  invitations.
- **Q4a, D18 stop rule:** not enforced. `/backend/invitations` shows per batch how many were
  invited and accepted, and each acceptor's publish-by date. The founders apply D18; "published"
  arrives with E02-S03.
- **Q5a, expiry:** an unaccepted link expires 14 days after it was issued. "New link" re-issues it:
  a new token and a new 14-day expiry, and the old link stops working.
- **Q6a, deadline:** publish-by = acceptance + 14 days. It is shown to the mentor (invite page and
  `/mentor`) and the operator (`/backend/invitations`); nothing happens automatically when it
  passes. Dates are calendar dates in UTC, shown as "24 January 2027 (UTC)". Before acceptance the
  page says "14 days after you accept" and shows today + 14 d only as an example.

**Reused from E01; nothing parallel is introduced:**

| Need | E01 primitive |
|---|---|
| Grant `mentor` | `RoleService.grant(userId, "mentor", { by })`: idempotent, audited, refuses unverified accounts (D30) |
| Operator-only screens/actions | new permission `mentor.invite` → operator in `permissions.ts`; `definePage` / `defineAction` |
| Who is accepting | `CurrentActor` (`email`, `emailVerified`) |
| Audit + retention | `AuditLog.record` with new `AuditAction`s and `AUDIT_RETENTION` entries |
| Token storage | `hashToken` (sha-256) from `@devmentor/db`; raw token never stored |
| Time | `Clock` (expiry, publish-by) |
| Retention of PII | `npm run auth:cleanup`, extended with one more table |
| "Sign in with GitHub to accept" | E01's GitHub start route with `next`, its conversion warning, and its E02-S01 note |
| Forms | `ActionResult` contract; frontend `ActionForm`/`Field`; backend shadcn `input`/`label` (E01 deferred them to this story) |
| Mismatch error | E01's `github_email_mismatch` code |

**Alternatives that lost:**
- *App-sent invitation emails (Q1b):* needs a mail provider and adds the email channel that
  reopens D30.
- *Bearer links (Q2a):* a forwarded link would make its holder a mentor; Q2b chose binding.
- *Storing the raw or encrypted token so the link can be shown again:* the hash plus "New link"
  covers a lost link without a recoverable secret at rest.
- *A batch derived from creation order (Q3b):* revocations would shift batch membership and make
  the D18 count unstable.
- *An invitation code typed into `/register`:* `/register` creates password accounts, and D30 bars
  password accounts from the mentor role.

**Market check.** GitHub organization invitations and GitLab/Discourse invites converge on what
this spec does: a single-use, expiring token; bound to an identity; revocable and re-sendable; the
grant recorded in an audit log. They also carry what this spec skips: bulk CSV import, reminder
emails and invite quotas per inviter. With two operators and batches of 20, none of these is needed
in 1.0.

## 📝 Architecture

```mermaid
flowchart LR
  classDef new fill:#2f6feb,color:#fff,stroke:#1b4fb0
  classDef e01 fill:#e5e7eb,color:#111,stroke:#9ca3af
  ops["/backend/invitations\n(definePage, mentor.invite)"]:::new
  opsActions["start batch / create / new link / revoke\n(defineAction, mentor.invite)"]:::new
  accept["/invite/[token]\n(definePage, public)"]:::new
  acceptAction["acceptInvitationAction\n(defineAction, signed-in)"]:::new
  svc["InvitationService (scoped)"]:::new
  role["RoleService.grant"]:::e01
  audit["AuditLog"]:::e01
  gh["GitHub sign-in\n(next = /invite/token)"]:::e01
  ops --> svc
  opsActions --> svc
  accept --> svc
  accept -.anonymous / unverified.-> gh
  acceptAction --> svc
  svc --> role
  svc --> audit
  role --> audit
```

Takeaway: the only new server component is `InvitationService`. Granting and auditing stay in E01's
services and run inside the same transaction.

**New code:**

| Package | Code |
|---|---|
| `db` | entities `InvitationBatch`, `MentorInvitation`; migration `--name mentor-invitations` + snapshot |
| `app/src/server/invitations/` | `invitation-service.ts`, `invitation-token.ts` (32 random bytes, base64url), constants `INVITATION_TTL_DAYS = 14`, `PUBLISH_WINDOW_DAYS = 14`, `BATCH_SIZE = 20`, `message-template.ts` |
| `app/src/server/access/` | `permissions.ts`: `mentor.invite` → operator; `audit-log.ts`: new actions + retention |
| `app/src/app/(backend)/backend/invitations/` | `page.tsx`, `actions.ts`, `_components/` (create form, copy-link panel, table) built on shadcn |
| `app/src/app/(frontend)/invite/[token]/` | `page.tsx`, `actions.ts` |
| `app/src/cli/auth-cleanup.ts` | one more retention rule (see Data Model) |
| `ui` | shadcn `input`, `label`, `table` via the CLI from `packages/app` |
| `next.config.ts` | `headers()`: `Referrer-Policy: no-referrer` for `/invite/:path*` |

**InvitationService** (scoped; `Pick<Cradle, "em" | "clock" | "roleService" | "auditLog">`). Every
mutating method owns one short explicit transaction on the request `em`, per E01's transaction
boundary:
- `startBatch(actor)`: lock the latest batch (`FOR UPDATE`). If it has no non-revoked invitation,
  return `ConflictError("batch_empty")`. Otherwise insert `number = latest + 1`; the first batch is
  1. The unique `number` arbitrates a race between the two founders: roll back and return
  `ConflictError("batch_started_elsewhere")`. Audit `invitation.batch_started`.
- `create(actor, { name, email })`: normalize the email as E01 does (trim + lower-case). Lock the
  latest batch; none → `ConflictError("no_batch")`. After the lock is granted, re-read the latest
  batch number. If another batch was started while this call waited (READ COMMITTED), return
  `ConflictError("batch_started_elsewhere")` instead of writing into the closed batch. Then refuse:
  - `ConflictError("batch_full")` when the batch already has 20 non-revoked invitations;
  - `ConflictError("invitation_exists")` when the email has a pending or expired, not revoked, not
    accepted invitation in any batch ("Issue a new link or revoke it"). A partial unique index
    enforces this in the database too; a violation maps to the same code;
  - `ConflictError("already_mentor")` when a user with that email already holds `mentor`. This is a
    design choice, not an AC: it keeps a batch slot from being spent on someone who is already a
    mentor.

  Otherwise generate a token, store `hashToken(token)` with `expiresAt = now + 14 d`, and audit
  `invitation.created`. Return `{ invitationId, link }`; the raw token lives only in this response.
- `reissue` and `revoke` lock the invitation row (`FOR UPDATE`) and re-check its state under the
  lock, so a race with `accept` ends as `invitation_closed`, never as a constraint error or a token
  rotated on an accepted invitation.
- `reissue(actor, invitationId)`: allowed for a pending or expired invitation. It replaces
  `tokenHash` and resets `expiresAt`, so the old link stops working. Accepted or revoked →
  `ConflictError("invitation_closed")`. Audit `invitation.reissued`. Returns the new link once.
- `revoke(actor, invitationId)`: allowed for a pending or expired invitation; sets `revokedAt` and
  frees its batch slot. Accepted invitations are not revoked here: removing a mentor is
  `npm run user:role -- revoke` (E01), and `/backend/invitations` shows that command. Audit
  `invitation.revoked`.
- `inspect(token, actor)` (read-only, for the page): returns one of `invalid | expired |
  accepted_by_you | needs_sign_in | needs_github | email_mismatch | ready`, plus the invitee name. It
  never returns the invited email. Revoked, unknown, or accepted by anyone other than the signed-in
  actor (including any anonymous visitor) → `invalid`.
  - `/invite/[token]` is a public `definePage`, which passes an anonymous actor by default (E01).
    Like E01's `/sign-in` and `/register`, the page resolves `CurrentActor.get()` explicitly to pick
    its state. This is E01's documented pattern, not a new primitive. The accept action re-checks
    everything; the page state is display only.
- `accept(actor, token)`, in one transaction:
  1. load the invitation by `tokenHash` with `FOR UPDATE`;
  2. unknown, revoked, or accepted by someone else → `NotFoundError("invitation_invalid")`; already
     accepted by this user → success (idempotent);
  3. `expiresAt <= now` → `ConflictError("invitation_expired")`;
  4. `!actor.emailVerified` → `ForbiddenError("unverified_account")` (D30, the same code
     `RoleService` uses);
  5. `actor.email !== invitation.email` → `ForbiddenError("github_email_mismatch")`;
  6. set `acceptedAt = now`, `acceptedBy = actor.userId`;
  7. `roleService.grant(actor.userId, "mentor", { by: { kind: "user", userId } })` on the same `em`
     (the nested `transactional` becomes a savepoint, not a second commit);
  8. audit `invitation.accepted`.

  The audit trail reads: `invitation.created` (operator) → `invitation.accepted` and `role.granted`
  (invitee, same transaction). `grant`'s `by` stays E01's user variant rather than a new
  `{ kind: "invitation" }` variant, so E01's contract is unchanged. The link back to the operator
  is `invitation.created`, kept as long as `role.granted` (both `forever`).

  Lock order is invitation row, then User row (taken by `grant`); no other path in this spec or E01
  locks in the reverse order. **Constraint for #32:** user deletion must not lock the User row
  first and then let the `set null` FK update invitation rows; it locks the invitation rows first.
  Any failure rolls back the acceptance and the grant together.
  `grant` refusing for an unverified account repeats step 4 as defence in depth.

Accept is a POST Server Action. Rendering `/invite/[token]` never changes state, so link
previews or prefetching cannot consume an invitation. Accept is not throttled: the token is 256
bits, and the action requires a signed-in session. Wrong-account attempts do not consume the
invitation.

## 📝 Data Model

| Entity (table) | Fields | Constraints / notes |
|---|---|---|
| `InvitationBatch` (`invitation_batch`) | `...baseProperties`, `number` int | unique `number`. No PII. Never deleted. |
| `MentorInvitation` (`mentor_invitation`) | `...baseProperties`, `batch` → InvitationBatch, `name` text? (1–100), `email` text? (normalized), `tokenHash` text, `expiresAt` datetime, `acceptedAt` datetime?, `acceptedBy` → User?, `revokedAt` datetime? | unique `tokenHash`; partial unique `email` where `acceptedAt` and `revokedAt` are null (one open invitation per email); index `batch`; FK `batch` `on delete restrict`; FK `acceptedBy` `on delete set null`. Checks: not both `acceptedAt` and `revokedAt`; `acceptedBy` set ⇒ `acceptedAt` set; `acceptedAt` null ⇒ `name` and `email` not null. |

- Status is derived, not stored: `accepted` (has `acceptedAt`), `revoked` (has `revokedAt`), `expired`
  (`expiresAt <= now`), otherwise `pending`. Publish-by = `acceptedAt + 14 d`, computed.
- The "who invited" information lives in the audit log (`invitation.created` actor), not on the
  row, so there are no operator ids to erase there.
- **Sensitive data:** `name` and `email` are personal data of people who may never become users.
  - `auth:cleanup` deletes invitations that were revoked or expired unaccepted **more than 90
    days** ago, judged by `revokedAt` or `expiresAt`, in the same bounded batches. 90 days covers a
    D18 readout and the decliner interviews.
  - Accepted invitations stay as the D18 record. When their user is deleted (#32), the FK sets
    `acceptedBy` to null, and the same cleanup clears `name` and `email` on accepted rows whose
    `acceptedBy` is null. The row and its `acceptedAt` stay, so past batch counts don't change. This
    is the stability Q3a chose batches for.
  - Only `tokenHash` is stored. The raw link appears once in the operator's action response and is
    never logged.
  - Audit `data` carries ids and the batch number, never `name` or `email`.

```mermaid
flowchart LR
    classDef newEntity fill:#2f6feb,color:#fff,stroke:#1b4fb0
    classDef existingEntity fill:#e5e7eb,color:#111,stroke:#9ca3af
    entity_1["InvitationBatch"]:::newEntity
    entity_2["MentorInvitation"]:::newEntity
    entity_3["User (E01)"]:::existingEntity
    entity_4["UserRole (E01)"]:::existingEntity
    entity_5["AuditEvent (E01)"]:::existingEntity
    entity_1 -->|1-n| entity_2
    entity_3 -->|"1-n (acceptedBy)"| entity_2
    entity_3 -->|1-n| entity_4
    entity_2 -.->|"1-n (soft, subjectId)"| entity_5
```

`User`, `UserRole` and `AuditEvent` are E01 entities, specified but not yet in code. One migration
adds both tables.

## 📝 API Contracts

| Entry | Access | Input (zod) | Result |
|---|---|---|---|
| `startBatchAction` | `mentor.invite` | — | `ok({ number })` / `fail(batch_empty \| batch_started_elsewhere)` |
| `createInvitationAction` | `mentor.invite` | `name` (1–100), `email` | `ok({ invitationId, link })` / `fail(validation_error \| no_batch \| batch_full \| invitation_exists \| already_mentor)` |
| `reissueInvitationAction` | `mentor.invite` | `invitationId` (uuid) | `ok({ link })` / `fail(not_found \| invitation_closed)` |
| `revokeInvitationAction` | `mentor.invite` | `invitationId` (uuid) | `ok()` / `fail(not_found \| invitation_closed)` |
| `acceptInvitationAction` | signed-in | `token` (base64url, 43 chars) | redirect `/mentor` / `fail(invitation_invalid \| invitation_expired \| unverified_account \| github_email_mismatch)` |
| `/backend/invitations` | `mentor.invite` | — | page |
| `/invite/[token]` | public | `token` path segment | page; malformed, unknown, revoked or someone else's accepted token → `notFound()` (404) |

- `link` = `${APP_URL}/invite/<token>`, using E01's `APP_URL`. It is returned only to the operator
  who just created or reissued it. This is a deliberate exception to E01's "raw token never in
  `ActionResult`" rule, which is about session tokens. The invitation token's purpose is to be
  handed over.
- New `AuditAction`s and their `AUDIT_RETENTION` entries:

  | Action | Subject | Retention |
  |---|---|---|
  | `invitation.batch_started` | batch | `forever` (tiny; dates the D18 windows) |
  | `invitation.created` | invitation | `forever` (the operator side of a `role.granted`, kept as long) |
  | `invitation.reissued`, `invitation.revoked` | invitation | 365 days |
  | `invitation.accepted` | invitation | `forever` (explains a `role.granted`, which is kept forever) |

- No new env vars and no new Route Handlers. `/invite/*` gets the `Referrer-Policy` header.

## 📝 UI/UX

**`/backend/invitations`** (shadcn, theme tokens; linked from the `/backend` dashboard):
- Header: "Batch N · k of 20 invited · a accepted" and a "Start batch N+1" button. Before any batch
  exists, it shows "Start batch 1" only.
- Form: name and email, then "Create invitation". On success, a panel shows the link with a "Copy"
  button and a copyable message: the link, the ask "Please publish at least one bookable session
  within two weeks of accepting", and "Sign in with the GitHub account whose primary verified email
  is <email>". The panel states that the link is shown once; "New link" replaces it. The operator
  edits the text before sending; the founders' invitation wording is still open (mentor list note).
- Table grouped by batch (newest first): name, email, status badge, link expiry or accepted date,
  publish-by date with days left (accepted only), accepting account name. Actions: "New link"
  (pending/expired) and "Revoke" (pending/expired). For accepted rows, a hint gives the
  `user:role revoke` command.
- Batch summary per batch: invited (non-revoked), accepted, and acceptors whose publish-by date has
  passed. This is the D18 readout that Q4a asks for; "published" is added by E02-S03.

**`/invite/[token]`** (frontend, Tailwind, dynamic). It always shows "<name>, you're invited to
mentor on DevMentor" and the ask: "By accepting, you agree to publish at least one bookable session
within 14 days of accepting (if you accept today: by <today + 14 d> (UTC))." Then, by state:

| State | Shows |
|---|---|
| `needs_sign_in` (anonymous) | "Mentors sign in with GitHub. Use the GitHub account whose primary verified email is the one this invitation was sent to." E01's conversion warning, then "Continue with GitHub" (`next=/invite/<token>`). |
| `needs_github` (signed-in, unverified password account) | E01's note "Sign in with GitHub to accept this invitation", the conversion warning, and "Switch to GitHub" (`next=/invite/<token>`). |
| `email_mismatch` | Code `github_email_mismatch`: "This invitation was sent to a different email than your account's verified email. Sign in with the GitHub account whose primary verified email is the invited one, or ask the founder who invited you to invite your account's email." A "Sign out" button. The invited email is not shown. |
| `ready` | "Accept invitation" (form → `acceptInvitationAction`), then redirect to `/mentor`. |
| `accepted_by_you` | "You've already accepted" and a link to `/mentor`. |
| `invalid` | 404 (`notFound()`): unknown, revoked or replaced links, and links accepted by anyone other than the signed-in actor, anonymous visitors included. |
| `expired` | "This invitation has expired. Ask the founder who sent it for a new link." |

GitHub unconfigured: no button, and "GitHub sign-in is unavailable here" (E01 wording).

**`/mentor`** (E01 placeholder): adds "Publish a bookable session by <date> (UTC)" for a mentor
with an accepted invitation. This is the "shown to the mentor" part of Q6a; E02-S02/S03 keep the
line as they replace the placeholder.

## 📝 Delta

### Capability: mentor-invitations

#### ADDED Requirement: Operators issue invitations in batches of at most 20
The system SHALL let only operators start a batch and create invitations in the latest batch, and
SHALL refuse a 21st non-revoked invitation in one batch.

##### Scenario: Operator creates an invitation
- WHEN an operator creates an invitation for a name and email in batch 1
- THEN a single-use link is shown once, and the invitation is listed as pending with a 14-day expiry

##### Scenario: Batch is full
- WHEN batch 1 holds 20 non-revoked invitations and the operator creates another
- THEN it is refused with `batch_full`, and nothing is stored until the operator starts batch 2

##### Scenario: Non-operator
- WHEN a mentee or mentor opens `/backend/invitations` or calls an invitation action
- THEN they get 403 / `forbidden`, and nothing changes

#### ADDED Requirement: An invited person becomes a mentor by accepting
The system SHALL grant `mentor` when a signed-in account whose verified email equals the
invitation's email accepts a pending invitation, and SHALL make the link unusable afterwards.

##### Scenario: Accept with the invited GitHub account
- WHEN the invitee opens the link, signs in with GitHub (primary verified email = invited email) and
  accepts
- THEN they reach `/mentor`, the invitation is accepted, and `role.granted` and
  `invitation.accepted` are recorded

##### Scenario: Wrong account
- WHEN a GitHub-verified account with a different email accepts
- THEN it is refused with `github_email_mismatch`, no role is granted, and the invitation stays
  pending

##### Scenario: Password-only account
- WHEN an unverified password account opens the link
- THEN it is asked to sign in with GitHub (with the conversion warning), and no accept button is
  shown

##### Scenario: Link used twice
- WHEN an accepted link is opened by another account
- THEN the page is 404 and no role is granted

#### ADDED Requirement: Nobody becomes a mentor without a valid invitation
The system SHALL offer no self-service path to the mentor role. Unknown, revoked, expired or
replaced links grant nothing.

##### Scenario: No invitation
- WHEN a user registers (password or GitHub) without an invitation
- THEN registration offers no mentor option, they hold no `mentor` role, and `/mentor` returns 403

##### Scenario: Made-up or missing token
- WHEN a signed-in, GitHub-verified user submits the accept action with an unknown or empty token,
  or opens `/invite/<random>`
- THEN the action returns `invitation_invalid` (or `validation_error` for an empty or malformed
  token), the page is 404, and no role is granted

##### Scenario: Expired, revoked or replaced link
- WHEN a link is used after 14 days, after revocation, or after "New link"
- THEN acceptance is refused (`invitation_expired`, or 404 for revoked/replaced), and no role is
  granted

#### ADDED Requirement: Every invitation asks for a bookable session within two weeks
The system SHALL show the invitee, before and after acceptance, the ask to publish at least one
bookable session within 14 days of accepting, with the date, and SHALL show the operator each
acceptor's publish-by date per batch.

##### Scenario: Ask and deadline
- WHEN an invitee accepts an invitation on UTC date D
- THEN the invite page asked them before accepting to publish within 14 days of accepting,
  `/mentor` shows "Publish a bookable session by D + 14 days (UTC)", and `/backend/invitations`
  lists the same date for that row

(Unit tests pin exact dates with `fixedClock`. E2E compares against the `accepted_at` the database
recorded, not a hard-coded date.)

##### Scenario: Deadline passes
- WHEN the publish-by date passes (E2E: `accepted_at` back-dated 15 days in the e2e database)
- THEN the operator's batch summary counts the mentor as past the deadline, and the mentor keeps
  their role

#### ADDED Requirement: Invitation personal data is bounded
The system SHALL delete invitations revoked or expired unaccepted more than 90 days ago in the
daily cleanup.

##### Scenario: Cleanup
- WHEN `auth:cleanup` runs over invitations revoked or expired 91 days and 89 days ago, and accepted
  ones
- THEN only the 91-day ones are deleted, and batches and accepted invitations remain

## 📝 Edge Cases & Failure Scenarios

| Case | Behavior |
|---|---|
| The invitee's existing DevMentor account was created from an older GitHub primary email (E01 never re-syncs `User.email`) | `github_email_mismatch`. The operator revokes the invitation and invites the account's email; the message says to ask the founder. |
| The invitee has a password-only mentee account with the invited email | `needs_github`. GitHub claim (E01 rule 4) verifies the email, removes the password, then `ready`. |
| The invitee's GitHub email is already linked to another GitHub account | E01 returns `github_conflict` on sign-in; the invitation stays pending. |
| Both founders start a batch at once | One wins; the other gets `batch_started_elsewhere` and reloads. |
| Both founders create the 20th invitation at once | The batch row lock serializes them; the second gets `batch_full`. |
| Two tabs accept at once | The invitation row lock serializes them: one acceptance and one grant; the second sees "already accepted" (idempotent). |
| The user already holds `mentor` (e.g. CLI) when accepting | Accept records the invitation; `grant` is a no-op (E01 idempotency). `create` refuses such an email up front (`already_mentor`). |
| Accepting a link fails mid-transaction (DB, audit) | Everything rolls back; the invitation stays pending; generic `internal_error`, and the user retries. |
| The operator loses the link before sending | "New link" (the old one stops working). |
| The link leaks (Referer, screenshot) | Hash-only storage and `Referrer-Policy: no-referrer`; email binding means only the invitee's account can use it. |
| The link sits in the GitHub OAuth `next` cookie | E01's 10-minute httpOnly cookie on `/api/auth/github`; only internal paths pass `safeRedirectPath`. |
| GitHub not configured (local dev) | The invite page says GitHub is unavailable; nobody can accept, as with E01's role rules. |
| Database down | `/invite/*` and `/backend/invitations` fail closed (500); nothing is granted. |

## 📝 Risks & Impact Review

- **Hard to reverse:** the `/invite/<token>` URL shape once links are sent (a rename must keep a
  redirect, `BACKWARD_COMPATIBILITY.md` §2), and the two tables (§3).
- **The CLI still grants `mentor` without an invitation** (E01, operator-only). It is not
  "registration", so R07 holds. But such mentors have no batch and drop out of the D18 count.
  AGENTS.md (Phase 3) tells operators to prefer invitations.
- **Email binding friction (Q2b):** invitees whose GitHub primary email differs from what the
  founders know need a second invitation. This is accepted for the forwarding protection.
- **D18 is advisory in the product (Q4a/Q6a):** the founders must read the batch summary. Making it
  binding later would need a superseding decision.
- **The raw invitation link is in an `ActionResult`:** intended and scoped to operator actions. The
  architecture test from E01 still applies, and no logging is added.
- **Sensitive data:** names and emails of non-users are kept at most about 104 days unless
  accepted. When a user is deleted (#32), their accepted row loses `name`/`email` in the next
  cleanup and keeps only the D18 count.

## 📝 Decisions in play

- R07/D08 — invitation only: kept. The accept action is the only product path to `mentor`; the
  E01 CLI is an operator tool.
- R17/D18 — batches of 20 and the two-week ask: implemented as a cap and a shown deadline; the stop
  rule is advisory (Q4a, Q6a; product owner 2026-12-01).
- D30 — active, respected: acceptance requires a verified email (only GitHub in 1.0); no email
  channel is added (Q1a), so its review trigger does not fire.
- R16/D24 (beachhead) and R18/D19 (operator = founders): unchanged; who to invite stays the
  operator's choice.
- Nothing is superseded.

## 📋 Phasing

Starts after E01 Phase 4 is merged (see Dependencies). **One implementation PR**, with both phases
as committed checkpoints, and one journal `.ai/runs/<start-date>-mentor-invitations-impl.md`.
Shipping Phase 1 alone would let operators send links that open a 404 while their 14-day expiry
runs, so the phases ship together.

1. **Phase 1 – Issue invitations (operator side).** Batches, create, new link, revoke, backend page.
   Leaves the app working: links can be created, and nothing can accept them yet.
2. **Phase 2 – Accept invitations (invitee side).** Invite page, accept action, mentor grant,
   `/mentor` deadline, cleanup, docs, archive. Closes #15.

## 📋 Implementation Plan

### Phase 1 – Issue invitations
1. **Entities + migration.** `InvitationBatch`, `MentorInvitation` (registered in
   `entities/index.ts`), `npm run db:migration:create -- --name mentor-invitations`, reviewed SQL
   (checks, FKs, unique `tokenHash`, partial unique open `email`), snapshot. Unit tests for the entity definitions; integration:
   `db:migrate` on the ephemeral DB.
2. **Permission and audit.** `mentor.invite` → operator; the five `AuditAction`s with their
   `AUDIT_RETENTION` entries (typecheck forces them). Unit tests: operator has it; mentor and mentee
   don't.
3. **`InvitationService`: startBatch / create / reissue / revoke** registered `.scoped()` in
   `Cradle`, with `Clock` and token generator. Unit tests for every refusal code, batch cap counting
   only non-revoked rows, normalization, re-issue invalidating the old hash, and audit on the
   transactional `em`, and the `batch_started_elsewhere` re-read after the lock. Integration (real
   PostgreSQL, black-box as in E01): the test holds a row lock on the batch (or invitation) from its
   own `pg` connection, fires the competing Server Action requests, then releases the lock. This
   covers the concurrent 20th create, create vs. start-batch, and revoke vs. accept (Phase 2). No
   test endpoint is added.
4. **Backend UI.** shadcn `input`, `label`, `table` via the CLI; `/backend/invitations` page, actions
   and components; dashboard link. Unit tests (jsdom) for form errors, the once-only link panel and
   table states. E2E `invitations.e2e.ts`: an operator starts batch 1, creates an invitation and
   sees the link; a mentee gets 403. `pageErrors()` empty.

### Phase 2 – Accept invitations
5. **`inspect` + `accept`** in `InvitationService`. Unit tests for each state and refusal, the
   idempotent second accept, `grant` called with `{ kind: "user" }` on the same `em`, and rollback
   when audit fails. Integration: two concurrent accepts give one grant and one `invitation.accepted`.
6. **`/invite/[token]` page + `acceptInvitationAction`**, plus the `Referrer-Policy` header in
   `next.config.ts` (covered by its config test). Unit tests per page state. E2E with E01's fake
   GitHub server: an anonymous visitor → GitHub → accept → `/mentor` shows the deadline; a
   different-email account gets `github_email_mismatch` and no role; reused, revoked, re-issued and
   expired links (`expires_at` back-dated in the e2e database) are refused; a plain registered user
   gets 403 on `/mentor`.
7. **`/mentor` publish-by line and `auth:cleanup` rule.** Unit tests at the 89/91-day boundaries;
   accepted rows and batches are kept; accepted rows whose `acceptedBy` is null get `name`/`email`
   cleared.
8. **Docs.** AGENTS.md "Access & entry points": invitations are the mentor path; prefer them over
   `user:role grant --role mentor`. `BACKWARD_COMPATIBILITY.md` §2 gets `/invite/[token]` and
   `/backend/invitations`; §3 gets the two tables. Comment on #32 with this spec's constraints:
   `acceptedBy` is set to null and cleanup scrubs `name`/`email`, and deletion must lock invitation
   rows before the User row.
9. **Archive the Delta** into `.ai/specs/capabilities/mentor-invitations.md`, move this spec to
   `implemented/`, and add lessons for any pitfalls.

Every step passes `npm run lint`, `typecheck`, `build` and `test:coverage` (100 %); steps 1 and 4–7
also run `npm run test:integration`.
