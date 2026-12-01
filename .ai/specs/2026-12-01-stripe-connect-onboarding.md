# Stripe Connect onboarding: a mentor becomes ready for payout (E02-S04)

Status: ready for implementation after prerequisites (product owner answered Q1–Q16, 2026-12-01).
Design-only. Blocked on E01 Phase 2/4, S02, S03 and both payments-foundation phases (Dependencies).
Issues: #18 (E02-S04), folding in #28 (E02-S04-T01); epic #9
Source: `.ai/specs/product-brief.md` (R05/D04, R09/D10, R18/D19, D16, D18), `.ai/specs/backlog.md`
Extends: `.ai/specs/2026-11-27-accounts-and-access.md` (mentor role, `mentor.workspace`, `definePage`/`defineAction`/`defineRoute`, `AuditLog`, CLI pattern, `APP_URL`)
Extends: `.ai/specs/2026-12-01-mentor-profile.md` (`/mentor` workspace card)
Extends: `.ai/specs/2026-12-01-domain-foundation.md`
Extends: `.ai/specs/2026-12-01-payments-foundation.md` (first consumer: lifecycle helper, Connect webhook, revision fence and `reconcile` retry helper; fulfils its consumer contract 7)
Supersedes: `.ai/specs/2026-12-01-mentor-prices-and-slots.md` — sections: Q6 bookable predicate (adds "payout not blocked", per Q12 here); Delta requirements "Prices and slots follow the profile's visibility" and "The first bookable moment is recorded once"; `MentorBookability.isBookable`/`recordIfBookable` hooks

## 📝 TLDR

**Today** no code or spec lets a mentor set up payouts. R05 requires Stripe Connect onboarding
before a mentor's first payout, and #20 (booking) and #22 (payout) depend on this story.
**Proposed (future behavior):**
- On `/mentor/payouts` a mentor picks their country. For EEA and UK countries, DevMentor creates
  a Stripe **Express** account and redirects them to Stripe-hosted onboarding.
- Any other country is refused up front with "Stripe can't pay you through DevMentor in this
  country". No Stripe account is created, and the mentor stops being bookable.
- Stripe reports readiness through the Connect webhook (`account.updated`,
  `capability.updated`) and an on-return refresh. Both use payments-foundation's revision fence.
  The mentor is **ready for payout** when Stripe's `transfers` capability is active and payouts
  are enabled with nothing overdue. #22 reads that state before any transfer.
- Founders get `npm run payments:connect -- list | refresh | reset`.

## 📝 Resolved product decisions (product owner, 2026-12-01)

| # | Question | Decision |
|---|---|---|
| Q1 | One spec or two (#18, #28)? | **One spec in three phases.** #28 (create a test-mode account and read its status) is Phase 1. |
| Q2 | Money flow | **The platform collects each payment; #22 later transfers the mentor's share** (Stripe "separate charges and transfers"). A mentor needs only the `transfers` capability; booking does not need Connect. The platform carries refunds, chargebacks and negative balances. |
| Q3 | Account type | **Express**: Stripe-hosted onboarding plus Stripe's Express Dashboard; the platform controls payouts. |
| Q4 | Onboarding UX | **Redirect to Stripe-hosted onboarding** (Account Links). No new dependency. |
| Q5 | Supported countries | **EEA + UK** (EU 27, Iceland, Liechtenstein, Norway, United Kingdom): no cross-border payout fee from a Polish platform. Others are `unsupported`. Widening later is additive. |
| Q6 | Bookability | **Keep S03:** onboarding is not required to be listed or booked; #22 holds payouts until ready. Epic #9's "with Connect onboarding" outcome wording is tracker drift (not edited, payments-foundation Q13). Q12 narrows this for mentors who can never be paid. |
| Q7 | Business type | **Stripe asks** (individual or company); nothing is prefilled. Tax and DAC7 seller reporting go to the accountant as a pre-live gate next to domain-foundation Q11. |
| Q8 | Who can start | **Any user holding `mentor`**, immediately; no profile, approval or price is required. |
| Q9 | Stripe dashboard | **"View payouts on Stripe"** (Express Dashboard login link) once onboarding details are submitted. |
| Q10 | Operator tooling | **CLI only:** `payments:connect -- list \| refresh \| reset`. No `/backend` page. |
| Q11 | Role revoked / user deleted | **Stripe account untouched.** No Stripe-side deletion; readiness simply stops mattering. Erasure of the link is #32. |
| Q12 | Mentors who can never be paid | **`unsupported` and `rejected` make the mentor non-bookable.** Not-yet-onboarded mentors stay bookable (Q6). S03's predicate gains "payout not blocked"; existing D18 stamps are never rewritten. |
| Q13 | Changing country | **The mentor can change it freely while no Stripe account exists** (including from `unsupported`). After that, only founders can, via `payments:connect -- reset`, which deletes the unfinished Stripe account. It is allowed only if the account was never ready. |
| Q14 | Stripe needs more information | **Ready, then restricted:** "Stripe needs more information before you can be paid" plus "Continue on Stripe"; payouts held; still bookable. **Still ready, with a deadline:** a soft notice "Stripe needs more information by ‹date›". No email (no mailer exists). |
| Q15 | Test-mode accounts after #20 goes live | **Each account row stores its mode;** an other-mode row counts as "not started", so the mentor onboards again in live mode. |
| Q16 | Ready definition | **`transfers` active, `payouts_enabled`, and nothing past due.** "Submitted, Stripe is verifying" is `pending`. |

## 📝 Dependencies

- ⛔ **E01 Phase 2/4**: guards, `CurrentActor`, `Clock`, `AuditLog`, request scope and the `tsx` CLI pattern.
- ⛔ **S02 + S03 implemented**: `withMentorLock`, `MentorBookability`, `/mentor`, the public mentor page.
- ⛔ **Payments foundation, both phases**: `LifecycleService`, `state_transition`, webhook processor
  and registry, `StripeReconciliationService` (`observe`/`advance`/`reconcile`), Stripe config and client.
- Not needed: #20. Live keys stay refused until #20's spec lifts the guard, so this story runs in
  test mode end to end, and real mentors onboard only after #20 is live (S03 Q15 batch gate).
- **Unblocks:** #20 (the bookability check now includes "payout not blocked"; see Consumer
  obligations) and #22 (reads `ready`).

## 📝 Problem Statement

- #18 AC1: a mentor who completes onboarding is marked ready for payout.
- #18 AC2: a mentor without onboarding is not paid out when a first payout is due. #22 executes
  payouts; this story supplies the state it reads (`ConnectReadiness`).
- #18 AC3: when Stripe cannot serve the mentor's country, onboarding says so and the mentor
  cannot be paid out.
- #28: a test-mode Connect account can be created and its status read.
- Payments-foundation consumer contract 7: a reviewed refresh/reconcile CLI, a backfill, the
  first real-handler database race, failure/retry and fence-conflict integration tests, and
  friendly copy when fence retries run out.
- Stripe reports readiness asynchronously: events arrive minutes or days after the mentor
  returns, more than once and in no guaranteed order. Stripe can restrict a ready account later.

## 📝 Prior spec drift

Every related prior spec is an approved design, none implemented. `main` has only `/api/health`,
`HealthService` and an empty entity registry (`packages/db/src/entities/index.ts`). This spec
designs against those contracts. Epic #9's outcome ("a mentor with profile, prices, slots and
Connect onboarding appearing in the mentor list") contradicts S03 Q6 and Q6 here. The spec is
authoritative; correct the tracker text when #18 is picked up (payments-foundation Q13).

## 📝 Proposed Solution

1. **`connect_account` lifecycle** (`app/src/domain/lifecycles/connect-account.ts`, pure). One
   row per mentor per Stripe mode holds the country, the Stripe account id and the status.
2. **Mapping, not trust.** A pure `targetStatus(current, snapshot)` maps a freshly fetched Stripe
   account to a target state. Webhooks, the on-return refresh and the CLI all go through
   `ConnectAccountService.applySnapshot` and payments-foundation's `reconcile` helper.
3. **Start onboarding** (`startPayoutSetupAction`, POST): the country choice is persisted first,
   then the Stripe account is created with an idempotency key derived from the row. A crash in
   between is resumed by the next click.
4. **Hosted onboarding.** GET routes create a fresh single-use Account Link
   (`/mentor/payouts/continue`) or an Express login link (`/mentor/payouts/dashboard`) and 303
   to Stripe. `/mentor/payouts/return` refreshes the account, then 303s back to the page.
5. **Bookability.** S03's predicate gains "payout not blocked" (Q12). Writes that can unblock a
   mentor call `recordIfBookable`.
6. **Founder CLI** `payments:connect`: `list`, `refresh` (one mentor or all; also the backfill)
   and `reset` (Q13).

**Research.**
- *Stripe's marketplace guidance* (Express + separate charges and transfers) recommends: hosted
  Account Links, created on demand because they expire and are single-use; `refresh_url` that
  mints a new link; `return_url` that does not imply completion, so the platform re-reads the
  account; and readiness from capabilities and requirements, not `details_submitted`. We follow
  all of these.
- *Sharetribe, Medusa (Stripe Connect plugins) and Etsy/Airbnb-style marketplaces* let sellers
  list before payout setup and hold funds until then. That is Q6, except that an unpayable
  seller is hidden (Q12).
- *Requirements deadlines:* Stripe exposes `requirements.current_deadline` and `past_due`.
  Marketplaces show a banner before the deadline, which is Q14's soft notice.
- **Skipped:** embedded Connect components (Q4), our own KYC screens (Custom accounts), and
  mirroring every Stripe account field (payments-foundation rejects object mirroring; we store
  only status, deadline and a disabled-reason code).

**Alternatives rejected.**
- *Create the Stripe account on the first `/mentor/payouts` visit:* it creates unused accounts
  and fixes the country before the mentor chooses it.
- *Set readiness from `return_url` alone:* returning proves nothing (Stripe's own warning).
- *A full ISO country picker:* it collects a country we will never use. The picker lists the
  31 supported countries plus "My country isn't listed", which stores no country.
- *Store the Stripe account id only after creation, with no prior row:* a crash between Stripe's
  response and our commit would orphan accounts; persisting the intent first lets a retry reuse
  the same idempotency key (payments-foundation consumer contract 5).

## 📝 Architecture

```mermaid
flowchart LR
    classDef new fill:#2f6feb,color:#fff,stroke:#1b4fb0
    classDef dep fill:#fde68a,color:#111,stroke:#b45309
    classDef ext fill:#fff,color:#111,stroke:#111
    stripe["Stripe (test mode)"]:::ext
    page["/mentor/payouts + routes"]:::new
    cli["CLI payments:connect"]:::new
    svc["ConnectAccountService"]:::new
    map["targetStatus (pure)"]:::new
    h["account.updated / capability.updated handlers"]:::new
    ready["ConnectReadiness"]:::new
    proc["WebhookProcessor (foundation)"]:::dep
    rec["reconcile + fence (foundation)"]:::dep
    lc["LifecycleService (foundation)"]:::dep
    book["MentorBookability (S03, amended)"]:::dep
    lock["withMentorLock (S03)"]:::dep
    stripe -->|signed events| proc --> h --> svc
    page --> svc
    cli --> svc
    svc --> rec
    svc --> map
    svc --> lc
    svc --> lock
    svc -->|create / links| stripe
    rec -->|retrieve| stripe
    book --> ready
```

Every status change goes through `ConnectAccountService`, which uses the foundation's lifecycle
and fence. `MentorBookability` (S03) and #22 read status only through `ConnectReadiness`.

### Package placement

| Location | New code |
|---|---|
| `app/src/domain/lifecycles/connect-account.ts` | `connectAccountLifecycle` definition; `PAYOUT_BLOCKED_STATES` |
| `app/src/domain/payouts/` | `supported-countries.ts` (31 ISO codes + display names, `PLATFORM_COUNTRY = "PL"`), `target-status.ts` (`AccountSnapshot`, `targetStatus`), `payout-copy.ts` (status → mentor copy) |
| `db` | `entities/connect-account.ts` (registered); migration `--name connect-account` |
| `app/src/server/payouts/` | `connect-account-service.ts`, `connect-readiness.ts`, `stripe-account-snapshot.ts` (SDK object → `AccountSnapshot`), `connect-webhook-handlers.ts` (added to `WEBHOOK_HANDLERS`), `connect-errors.ts` |
| `app/src/server/stripe/stripe-config.ts` (foundation) | optional `STRIPE_API_BASE_URL`, test-mode only (Testing) |
| `app/src/domain/session-timing.ts` (S03) | pure `isBookable` input gains `payoutBlocked` |
| `app/src/server/mentor-offer/mentor-bookability.ts` (S03) | SQL predicate gains the payout-blocked clause |
| `app/src/app/(frontend)/mentor/payouts/` | `page.tsx`, `actions.ts`, `continue/route.ts`, `return/route.ts`, `dashboard/route.ts`, `_components/` |
| `app/src/app/(frontend)/mentor/page.tsx` (S02/S03) | payouts card |
| `app/src/app/(frontend)/mentors/[profileId]/page.tsx` (S02/S03) | blocked mentors show "Not taking bookings right now" |
| `app/src/cli/payments-connect.ts` | `main(argv, deps)`; scripts `payments:connect` (app + root) |
| `app/src/server/access/audit-log.ts` (E01) | `connect_account.started`, `.refreshed`, `.reset` |
| `packages/e2e` | `src/fake-stripe.ts` (programmable HTTP fake), `tests/connect-onboarding.e2e.ts`, `tests/connect-webhooks.e2e.ts` |

### Lifecycle `connect_account`

| Transition | From | To | Who |
|---|---|---|---|
| `mark_unsupported` | `not_created` | `unsupported` | mentor (start, other country) |
| `choose_supported` | `unsupported` | `not_created` | mentor (changes country) |
| `account_created` | `not_created` | `onboarding` | mentor (start) or a webhook that sees the account first |
| `submit` | `onboarding`, `restricted` | `pending` | Stripe snapshot |
| `verify` | `onboarding`, `pending`, `restricted` | `ready` | Stripe snapshot |
| `restrict` | `onboarding`, `pending`, `ready` | `restricted` | Stripe snapshot |
| `reject` | `onboarding`, `pending`, `ready`, `restricted` | `rejected` | Stripe snapshot |
| `reset` | `not_created`, `onboarding`, `pending`, `restricted`, `rejected` | `closed` | founder CLI (never ready) |

Initial `not_created`; `closed` is terminal. Every (from, to) pair maps to exactly one transition,
so `applySnapshot` derives the name from (`current`, `target`). A unit test asserts that
uniqueness. `PAYOUT_BLOCKED_STATES = ["unsupported", "rejected"]` (Q12).

### `targetStatus(current, s)` (pure)

`AccountSnapshot = { id, metadataRowId, detailsSubmitted, payoutsEnabled, transfers:
"active" | "pending" | "inactive" | "absent", pastDueCount, currentlyDueCount, currentDeadline:
Date | null, disabledReason: string | null }`. Rules in order:

1. `current ∈ {unsupported, rejected, closed}` → `current` (no account, founder-only, or
   terminal). `not_created` never reaches this function: `applySnapshot` first moves it by
   `account_created`, then evaluates it as `onboarding`.
2. `disabledReason` starts with `rejected.` → `rejected`.
3. `transfers = "active"` ∧ `payoutsEnabled` ∧ `pastDueCount = 0` → `ready` (Q16). Currently
   due items with a future deadline keep `ready` and drive Q14's soft notice.
4. `¬detailsSubmitted` → `onboarding` if current is `onboarding`, else `restricted`.
5. `pastDueCount > 0`, or `disabledReason` set and not one of `requirements.pending_verification`
   / `under_review` → `restricted` (Stripe needs something from the mentor).
6. `current = ready` → `restricted` (no longer payable; a mentor who has been paid out is never
   shown "checking your details" again).
7. Otherwise → `pending`: details submitted, nothing due from the mentor, Stripe verifying
   (Q16). This includes `restricted → pending` after the mentor supplies what was missing.

The `targetStatus` test table covers each rule from every non-terminal state, including
`pending_verification` from `onboarding`, `pending` and `restricted`.

### `ConnectAccountService` (scoped; `Pick<Cradle, "em" | "clock" | "lifecycle" | "stripeReconciliation" | "stripeClient" | "stripeConfig" | "mentorBookability" | "auditLog">`)

Stripe calls use the foundation client (`timeout: 3000`, `maxNetworkRetries: 0`).

- **`start(actor, countryOrOther)`**, mentor action:
  1. `withMentorLock(em, userId, tx => …)` (lock order invitation → User → profile →
     `connect_account`). Load the current-mode row whose status is not `closed`, `FOR UPDATE`.
     - No row: insert one (`not_created`, `livemode = config.livemode`, `country` = the choice
       or null for "other"). For "other", flush, then transition `mark_unsupported`.
     - `unsupported` row: "other" → nothing changes. A supported country → transition
       `choose_supported` **first** (the CHECK forbids a country on an `unsupported` row), then
       set the country, then `recordIfBookable(tx, userId, now)` (the mentor may become
       bookable again).
     - `not_created` row with `create_requested_at` null (never sent to Stripe): a supported
       country replaces the country; "other" sets `country = null`, flushes, then transitions
       `mark_unsupported`.
     - `create_requested_at` set, or any other status → `fail("already_started")`; the page
       links to "Continue on Stripe". The country is frozen once a create call may have reached
       Stripe (Q13: an account may exist).
     - For a supported country, set `create_requested_at = now` in this same transaction.
     - Audit `connect_account.started` with `{ countrySupported }`, no country code.
  2. Committed `not_created` with a supported country → `ensureStripeAccount(row)`, outside any transaction.
  3. The action redirects to `/mentor/payouts/continue` (supported), or `/mentor/payouts` (unsupported).
- **`ensureStripeAccount(row)`** (idempotent, resumable):
  - `stripe.accounts.create({ country, controller: { stripe_dashboard: { type: "express" },
    fees: { payer: "application" }, losses: { payments: "application" },
    requirement_collection: "stripe" }, capabilities: { transfers: { requested: true } },
    tos_acceptance: { service_agreement }, metadata: { devmentor_connect_account_id: row.id } },
    { idempotencyKey: "connect-create:" + row.id })`.
  - `service_agreement` is `"full"` for `PL`, else `"recipient"` (Stripe's cross-border payout
    rule). Step 1 re-verifies these parameters against the pinned API version's docs and records
    any change in the journal. No email, name or business type is prefilled (Q7).
  - Then, in one transaction: `UPDATE connect_account SET stripe_account_id = $acct WHERE id =
    $row AND stripe_account_id IS NULL`, and transition `account_created` (`unchanged` if a
    webhook got there first).
  - Stripe idempotency keys expire after 24 hours. When `create_requested_at` is older than 23
    hours, first look for an account whose `metadata.devmentor_connect_account_id` equals the
    row id and adopt it. **Mentor paths** read one page (`limit: 100`, within the 10 s budget); if
    it is not found and Stripe reports more pages, they fail `stripe_unavailable` and log
    `connect_adoption_needed` rather than risk a duplicate. **CLI** `refresh`/`reset` page
    through up to 10 pages. At D16 volume one page holds every account.
  - A Stripe error → `StripeUnavailableError` (`stripe_unavailable`, 503). The row stays
    `not_created`, and the next "Continue" retries with the same key.
- **`applySnapshot(tx, snapshot, by)`** (the `apply` half of every refresh), inside the
  foundation's fenced transaction:
  0. A deleted or missing account (`resource_missing` in `load`, or `snapshot.deleted`) is a
     no-op logged as `connect_account_deleted`; the event counts as processed.
  1. Find the row by `stripe_account_id = snapshot.id`, else by `id = snapshot.metadataRowId`
     **only if that row is `not_created`** with a null `stripe_account_id` (an event that beat
     `ensureStripeAccount`'s commit; then also set the id). Same mode only. Not found, or a
     metadata match in any other state → log `connect_account_unknown` (row id and account id
     only) and return; the event counts as processed. Accounts made by hand in the Dashboard are
     not ours.
  2. Lock the row (`SELECT … FOR UPDATE` under the foundation's `SET LOCAL lock_timeout = '1s'`
     success/rollback discipline). If `not_created`, transition `account_created` first.
  3. `target = targetStatus(row.status, snapshot)`. If `target = ready` and `first_ready_at` is
     null, set it and flush **before** `verify` (CHECK `ready ⇒ first_ready_at`). If
     `target ≠ row.status`, transition by the unique name.
  4. Always store `details_submitted`, `requirements_due_by = currentDeadline` and `requirements_due =
     currentlyDueCount > 0 ∨ pastDueCount > 0`, and `disabled_reason` (allowlisted:
     `requirements.past_due`, `requirements.pending_verification`, `rejected.*`, `under_review`,
     `other`; anything else → `other`).
  An `InvalidTransitionError` cannot occur for a mapped target. If it does (a lifecycle bug), it
  rethrows, as payments-foundation consumer contract 3 requires.
- **`refresh(row, by)`** = `stripeReconciliation.reconcile(() => retrieve(row.stripeAccountId),
  (tx, snap) => applySnapshot(tx, snap, by), { deadline })`. It is used by the return route
  (`by = user`) and the CLI (`by = cli`). Rows without a Stripe account, and `closed` rows, are
  skipped. A `not_created` row with `create_requested_at` set first runs the adoption above. Exhausted
  conflicts → `ReconciliationConflictError`.
- **`reset(row, osUser)`** (CLI, Q13): refused when `first_ready_at` is set (`ever_ready`) or the
  status is `unsupported`/`closed`. Order:
  1. If the row has no Stripe id but `create_requested_at` is set, run the CLI adoption first.
     Then `stripe.accounts.del(acct)` when an account is known; `resource_missing` counts as
     already deleted. With no account, nothing is called at Stripe.
  2. `withMentorLock`, transition `reset`, `recordIfBookable` (a reset from `rejected` unblocks).
  3. Audit `connect_account.reset`.
  A failed delete leaves the row unchanged (exit 1). A failure after the delete is fixed by
  re-running `reset`, which treats `resource_missing` as done. Stripe refuses to delete accounts
  with a non-zero balance; that cannot happen for a never-ready account under Q2.

### Webhook handlers (Connect source)

`account.updated` and `capability.updated` share `load(meta)`: `accounts.retrieve(meta.accountId)`
from the platform (no `stripeAccount` header), converted by `stripe-account-snapshot.ts`. `apply`
calls `applySnapshot(ctx.scope …, snapshot, { kind: "stripe", eventId })`. The processor's fence
and in-request retry (payments-foundation Q12) cover overlapping deliveries. Dashboard: subscribe
the Connect endpoint to exactly these two types.

### `ConnectReadiness` (scoped, read-only)

`status(userId): Promise<"ready" | "not_ready" | "blocked" | "unavailable">`, for the current mode
(`unavailable` when Stripe is unconfigured). `ready` ⇔ status `ready`. `blocked` ⇔ status in
`PAYOUT_BLOCKED_STATES`. #22 calls it inside its operation transaction and still re-checks the
live capability at the transfer (payments-foundation contract 5).

### Bookability amendment (S03, Q12)

- Pure `isBookable({ profilePublic, hasPrices, slots, payoutBlocked }, now)` requires `¬payoutBlocked`.
- SQL `isBookable(tx, userId, now)` adds `NOT EXISTS (SELECT 1 FROM connect_account WHERE
  user_id = $1 AND livemode = $mode AND status IN ('unsupported','rejected'))` with `$mode =
  config.livemode`. **When Stripe is unconfigured, the clause is omitted** and `payoutBlocked`
  is false in both forms, matching `ConnectReadiness = unavailable`. The shared-fixture test
  asserting that the SQL and pure forms agree gains blocked and unconfigured cases.
- New `recordIfBookable` hooks: `start` (`choose_supported`) and `reset`. Both run in
  `withMentorLock`. Transitions into a blocked state only make a mentor less bookable, so they
  need no hook and need no User lock (webhooks lock only `connect_account`).
- Stamps already written are never changed. The public page and E03-S01's list form use the
  same predicate. **#20 must evaluate the full `isBookable`**, not only `isOfferable`, inside
  its booking transaction (backlog note).

### Routes and actions

| Entry | Access | Behaviour |
|---|---|---|
| `startPayoutSetupAction` | `mentor.workspace` | input `country`: one of the 31 codes or `"other"`. Redirect as above, or `fail(validation_error \| already_started \| stripe_unavailable \| stripe_not_configured \| busy)` |
| `GET /mentor/payouts/continue` | `mentor.workspace` (`defineRoute`) | ensures the account exists (resumes `not_created`), creates an Account Link (`type: account_onboarding`, `collection_options.fields: eventually_due`, `refresh_url` = this route, `return_url` = `/mentor/payouts/return`, both from `APP_URL`), then 303 to its URL. Only for `not_created`/`onboarding`/`pending`/`restricted`, and for `ready` with requirements due; otherwise 303 to the page. Stripe failure → 303 `/mentor/payouts?error=stripe_unavailable`. `Cache-Control: no-store` |
| `GET /mentor/payouts/return` | `mentor.workspace` | `refresh(row, user)`; 303 to `/mentor/payouts?refreshed=1`, or `?refreshed=busy` on an exhausted conflict, or `?error=stripe_unavailable` |
| `GET /mentor/payouts/dashboard` | `mentor.workspace` | `details_submitted` true: `accounts.createLoginLink`, 303. Otherwise, or on a Stripe error, 303 to `/mentor/payouts?error=stripe_unavailable` (error) or the page |
| `/mentor/payouts` | `mentor.workspace` (`definePage`, dynamic) | page (UI/UX) |

**Why GET with side effects.** Stripe calls `refresh_url` and `return_url` with a top-level GET,
so these routes must accept GET. `/continue` may create the Stripe account (resuming `start`) and
mint a link; `/return` runs a fenced refresh, which writes the row and advances the global fence.
Every effect is idempotent and scoped to the session's own mentor. No id is taken from the URL.
A cross-site GET (sent with SameSite=Lax cookies) can at most re-run the mentor's own
resume/refresh and send them to their own Stripe onboarding. Guards:
- `/return` and `/continue` use E01's throttle with a per-user bucket `payouts:refresh:user`
  (10 per 10 minutes). Over the limit they 303 to the page without calling Stripe;
- the page renders these as plain `<a>` elements, never `next/link`, so nothing prefetches them;
- `/dashboard` only mints a login link.
E01's Origin check stays for the POST action.

## 📝 Data Model

| Entity (table) | Fields | Constraints / notes |
|---|---|---|
| `ConnectAccount` (`connect_account`) | `...baseProperties`, `user` → User? (FK **on delete set null**, Q11), `livemode` bool, `country` char(2)?, `stripeAccountId` text?, `...lifecycleProperties(connectAccountLifecycle)` (`status`, `statusChangedAt`), `createRequestedAt` timestamptz?, `detailsSubmitted` bool default false, `firstReadyAt` timestamptz?, `requirementsDue` bool default false, `requirementsDueBy` timestamptz?, `disabledReason` text? | Partial unique (`user_id`, `livemode`) `WHERE status <> 'closed' AND user_id IS NOT NULL`; unique `stripe_account_id`. CHECKs: status set (lifecycle); `country ~ '^[A-Z]{2}$'` when not null; `status = 'unsupported'` ⇒ `country IS NULL AND stripe_account_id IS NULL AND create_requested_at IS NULL`; `create_requested_at IS NULL OR country IS NOT NULL`; `stripe_account_id IS NOT NULL OR status IN ('not_created','unsupported','closed')`; `status <> 'ready' OR first_ready_at IS NOT NULL`; `disabled_reason` in the allowlist. Index (`status`) for `list`. |

- **One active row per mentor per mode** (Q15). `closed` rows stay as history. Status history
  lives in the foundation's `state_transition` (`lifecycle = 'connect_account'`, subject = row id).
- **Personal data.** `stripe_account_id` and `country` are personal data while linked to a user;
  low sensitivity. All identity, bank and tax data stays at Stripe. Nothing is logged except
  row ids, status and allowlisted codes. Deleting the user nulls `user_id` and keeps the row
  for #22's reconciliation of past payouts (Q11). Erasure of the Stripe link is #32. S02's
  privacy notice gains: "Payout details are handled by Stripe. DevMentor stores your Stripe
  account id, your country and whether you can be paid."
- **Migration** `connect-account`, additive, with checks declared on the entity. `down()` drops
  the table only before any real account exists; afterwards roll back code only.

```mermaid
flowchart LR
    classDef newEntity fill:#2f6feb,color:#fff,stroke:#1b4fb0
    classDef existingEntity fill:#e5e7eb,color:#111,stroke:#9ca3af
    entity_1["ConnectAccount"]:::newEntity
    entity_2["User (E01)"]:::existingEntity
    entity_3["StateTransition (payments-foundation)"]:::existingEntity
    entity_4["StripeEvent (payments-foundation)"]:::existingEntity
    entity_2 -->|"1-n (one active per mode; set null)"| entity_1
    entity_3 -.->|"n-1 soft, by (lifecycle, subjectId)"| entity_1
    entity_3 -.->|"n-1 soft, by stripeEventId"| entity_4
```

## 📝 API Contracts

Routes and actions: see Architecture. CLI (founders, D19 shell trust boundary; E01 exit codes):

| Command | Result |
|---|---|
| `npm run payments:connect -- list [--status <s>] [--limit N]` | All current-mode rows by default (limit 1–500, default 100), newest `statusChangedAt` first: `mentor@example.com PL ready since=2026-12-03 due=- acct_…` (`deleted-user` when `user_id` is null; `due=<date>` when requirements are due). `No accounts.` when empty. Exit 0. Works without Stripe configured |
| `npm run payments:connect -- refresh --mentor <email> \| --all` | Refreshes accounts with a Stripe id (`--all`: at most 500, oldest `updated_at` first). Prints `acct_… ready (was pending)` / `unchanged` / `busy` / `failed code=…` per account. Audit `connect_account.refreshed` once per run with counts (and the row id for `--mentor`). Exit 1 if any account failed; unconfigured → exit 1 `stripe_not_configured` |
| `npm run payments:connect -- reset --mentor <email>` | Q13 reset; prints `Reset acct_…: closed`. Refusals: `ever_ready`, `not_found`, `nothing_to_reset`. Exit 1 |

Audit actions (author default, open to override): `connect_account.started`, `.refreshed`
and `.reset`, ids and codes only, retention `forever`, like the foundation's
`stripe_event.replayed`. Payout-related history is wanted for disputes (#26).

`STRIPE_SECRET_KEY` (foundation): a restricted key now also needs write access to Accounts,
Account Links and Login Links, and read access to Accounts.

## 📝 UI/UX

`/mentor/payouts` uses `(frontend)` Tailwind with E01's form primitives. One heading
("Payouts") and one status block, with copy from `payout-copy.ts`:

| State | Copy | Controls |
|---|---|---|
| No current-mode row | "DevMentor pays you through Stripe. You need this before your first payout, not to be booked." | Country `<select>` (31 countries by English name, then "My country isn't listed"), "Continue to Stripe" |
| `unsupported` | "Stripe can't pay you through DevMentor in your country yet, so mentees can't book you for now. The founders can see this and will be in touch." | "I picked the wrong country": the same form |
| `not_created`, `onboarding` | "Finish setting up payouts on Stripe." | "Continue on Stripe" |
| `pending` | "Stripe is checking your details. This can take up to a few days." | "View payouts on Stripe" |
| `ready` | "You're ready to be paid out." Plus, when requirements are due: "Stripe needs more information by ‹date›." | "View payouts on Stripe"; "Continue on Stripe" when due |
| `restricted` | "Stripe needs more information before you can be paid. Your payouts are held until then." | "Continue on Stripe", "View payouts on Stripe" |
| `rejected` | "Stripe can't work with this account, so mentees can't book you for now. Please contact the founders." | none |
| Stripe unconfigured | "Payout setup isn't available yet." | none |

- Flash messages: `?refreshed=1` → none (the state speaks); `?refreshed=busy` → "Stripe is still
  updating your account. Refresh this page in a moment." (payments-foundation Q12);
  `?error=stripe_unavailable` → "Stripe isn't responding. Please try again in a few minutes."
- Dates use `formatInZone` with "(Warsaw time)". Stripe buttons are links styled as buttons, marked
  as leaving the site ("opens Stripe"). The status block is an `aria-live="polite"` region.
- `/mentor` gains a "Payouts" card with a one-line status ("Not set up", "Waiting for Stripe",
  "Ready", "Action needed", "Not available in your country", "Contact the founders") linking to
  `/mentor/payouts`.
- Public mentor page (S03): for a blocked mentor, the offer section shows "Not taking bookings
  right now." with no prices or times. The profile itself stays as S02 defines.

## 📝 Delta

### Capability: payout-onboarding

#### ADDED Requirement: A mentor starts payout setup for a supported country
The system SHALL let a mentor choose one of the 31 supported countries, create one Stripe
Express account for them in the current mode, and send them to Stripe-hosted onboarding.

##### Scenario: Start and resume
- WHEN a mentor picks `PL` and the Stripe create call fails, and the mentor then clicks "Continue on Stripe"
- THEN one `connect_account` row exists, the second attempt reuses the same idempotency key, and exactly one Stripe account is linked

#### ADDED Requirement: An unsupported country is refused before Stripe
The system SHALL record "My country isn't listed" as `unsupported` with no country and no
Stripe account, tell the mentor they cannot be paid there, and let them choose again.

##### Scenario: Wrong country corrected
- WHEN a mentor picks "My country isn't listed", then picks `DE`
- THEN no Stripe call happens for the first choice, the page shows the unsupported copy, and the second choice creates the account

#### ADDED Requirement: Stripe decides readiness
The system SHALL mark a mentor `ready` only from a freshly fetched Stripe account with
`transfers` active, payouts enabled and nothing past due, and SHALL never set it from the return
redirect alone or from an event payload.

##### Scenario: Ready after verification
- WHEN Stripe's account becomes payable and `account.updated` arrives
- THEN the row becomes `ready`, `first_ready_at` is set, and one `state_transition` row with actor `stripe` exists

##### Scenario: Return before Stripe finishes
- WHEN the mentor returns and the fetched account's `transfers` capability is not active yet (Stripe verifying)
- THEN the row is `pending` (details submitted) or `onboarding` (not submitted), never `ready`

##### Scenario: Verification pending is not restricted
- WHEN a submitted account has `disabled_reason = requirements.pending_verification` and nothing past due
- THEN the row is `pending` and the page says Stripe is checking the details

#### ADDED Requirement: A ready account that Stripe restricts holds payouts
The system SHALL show a restricted or deadline notice, keep the mentor bookable, and report
`not_ready` to payouts while restricted.

##### Scenario: Restricted after ready
- WHEN a fetched account that was `ready` has a past-due requirement
- THEN the row is `restricted`, `ConnectReadiness.status` is `not_ready`, and `/mentor/payouts` shows the held-payout copy

#### ADDED Requirement: Out-of-order and overlapping Stripe observations converge
The system SHALL apply only snapshots fenced against the revision observed before their fetch,
and SHALL re-fetch on conflict.

##### Scenario: Older snapshot loses
- WHEN two deliveries overlap, B fetches `restricted`, Stripe becomes payable, and A fetches and commits `ready` before B applies
- THEN B's attempt conflicts, re-fetches, and the row stays `ready`

#### ADDED Requirement: Founders list, refresh and reset payout accounts
The system SHALL let founders list accounts by status, refresh them from Stripe, and reset an
account that never became ready, with an audit event per run.

##### Scenario: Reset refused after ready
- WHEN `reset` names a mentor whose account was ever ready
- THEN it exits 1 with `ever_ready` and nothing changes at Stripe or in the database

### Capability: mentor-offer

#### MODIFIED Requirement: Prices and slots follow the profile's visibility
The system SHALL let a mentor prepare prices and slots while the profile is unpublished or
awaiting approval. It SHALL show them only while the profile is public **and the mentor's payout
account in the current Stripe mode is not `unsupported` or `rejected`**, and SHALL delete them with
the profile. While payout is blocked, the public page shows "Not taking bookings right now."
instead of prices and times. With Stripe unconfigured, nothing is blocked.

##### Scenario: Prepared before approval
- WHEN a mentor with an awaiting profile saves prices and a slot, and a founder approves the
  profile
- THEN the page shows them only after approval

##### Scenario: Unpublish and re-publish
- WHEN the mentor unpublishes and later re-publishes
- THEN the page returns 404 meanwhile (S02), and after re-publishing it shows the stored prices
  and the slots that are still offerable

##### Scenario: Delete the profile
- WHEN the mentor deletes their profile
- THEN their prices and slots are deleted with it

##### Scenario: Blocked mentor
- WHEN a public, priced mentor with an offerable slot chooses "My country isn't listed"
- THEN their page shows "Not taking bookings right now." with no prices or times, and choosing a
  supported country shows them again

Frozen by: `packages/e2e/tests/mentor-offer.e2e.ts`

#### MODIFIED Requirement: The first bookable moment is recorded once
The system SHALL record on the mentor's latest accepted invitation, once, the time at which the
mentor is first observed bookable by a supported write hook: public profile, both prices, at
least one slot starting at least 2 hours ahead, **and a payout account that is not
`unsupported` or `rejected`**. Supported write hooks are S03's (price save, slot publish, S02
save and approval, S01 acceptance of a re-invitation) plus **a change from an unsupported to a
supported country and a founder payout reset**. Normally this is the first bookable moment;
for the accepted role-regrant exception it is the next supported write, never backdated.
It SHALL never clear or move that time. These scenarios require the latest invitation's
publish window to exist; CLI-granted mentors with no invitation receive no stamp.

##### Scenario: Slot completes the offer
- WHEN an approved mentor with prices and no blocked payout account publishes their first
  offerable slot at time T
- THEN `first_bookable_at = T` on their latest accepted invitation

##### Scenario: Approval completes the offer
- WHEN a mentor prepared prices and an offerable slot and a founder approves the profile at A
- THEN `publish_window_started_at = first_bookable_at = A`

##### Scenario: Sticky
- WHEN the mentor later deletes every slot, unpublishes, deletes the profile, or their payout
  account becomes `rejected`
- THEN `first_bookable_at` is unchanged

##### Scenario: Write that rolls back
- WHEN the slot insert's transaction fails after the stamp
- THEN neither the slot nor the stamp is stored

##### Scenario: Blocked payout prevents the stamp
- WHEN an approved, priced mentor with an `unsupported` account publishes an offerable slot
- THEN no stamp is written

##### Scenario: Unblocking completes the offer
- WHEN that mentor then picks `PL` at T
- THEN `first_bookable_at = T`

Frozen by: `packages/app/src/server/mentor-offer/mentor-bookability.test.ts`

## 📝 Edge Cases & Failure Scenarios

| Case | Behavior |
|---|---|
| Double click on "Continue to Stripe" | `withMentorLock` serializes; the partial unique index backstops; one row, one idempotency key, one account. |
| Webhook arrives before `ensureStripeAccount` commits | `applySnapshot` finds the row by metadata id, sets the Stripe id, and moves `not_created → onboarding`; the later commit is `unchanged`. |
| Crash after Stripe created the account | Row stays `not_created`; the next click reuses the key (≤ 24 h) or adopts the account by metadata (> 23 h). |
| Account Link expired or reused | Stripe sends the mentor to `refresh_url` (`/continue`), which mints a new link. |
| Mentor returns but Stripe is slow | `pending`; the webhook moves them later. |
| Fence conflict three times on return | `?refreshed=busy` copy; no write; the webhook or a reload converges. |
| Stripe down | Start/continue → `stripe_unavailable` copy; webhook → foundation failure path (500, retry, `list`). |
| Stripe rejects (fraud or terms) | `rejected`: not bookable, payouts blocked; founders see it in `list` and may `reset` (never-ready) after talking to the mentor. |
| A ready mentor is later rejected | `rejected`; `reset` refuses (`ever_ready`). Founders handle any held money by hand under R18/D19 with Stripe support. |
| Role revoked | Page and routes return 403; the row stays (Q11); `list` still shows it. Re-grant resumes at the same state. |
| User deleted | `user_id` null; `list` shows `deleted-user`; the account at Stripe is untouched (#32). |
| Account created in the Stripe Dashboard by hand | Unknown to us; events log `connect_account_unknown` and are processed with no effect. |
| Test-mode row after #20 goes live | Ignored (other mode); the mentor sees "No row" and onboards in live mode. |
| User refresh races a webhook on the same row | Fence plus row lock: one commits, the other re-fetches. Tested with a held pg transaction. |
| Founder reset races the mentor's return refresh | The reset deletes at Stripe first; a concurrent refresh then gets `resource_missing` → `stripe_unavailable`, no write; then the reset's transition wins under the row lock. |
| Country list changes | Adding a country is a code change only. Removing one leaves existing accounts alone; a removal needs its own decision. |
| Stripe unconfigured (dev, sandbox) | The page says "not available yet"; nothing is blocked (clause omitted); `list` still works. |
| Create timed out but Stripe made the account | `create_requested_at` froze the country; the retry reuses the key or adopts by metadata. A later "other" is refused (`already_started`). |
| Events for a deleted (reset) account | `load` maps `resource_missing` to a no-op; `refresh --all` skips `closed` rows. |

## 📝 Risks & Impact Review

- **Platform liability (Q2).** Separate charges and transfers make the platform responsible for
  refunds, chargebacks and negative balances. #20/#22 must design for it; no automatic refunds (R09).
- **Pre-live legal gate (Q7).** DAC7 seller reporting and the tax treatment of mentor payouts go to
  the accountant with domain-foundation Q11, before #20 lifts the live-key guard. This spec stores
  no tax data.
- **Stripe parameters.** The `controller` / `service_agreement` combination is verified against the
  pinned API version in Step 1. A cross-border recipient account cannot later gain card payments
  (not needed under Q2).
- **S03 amendment (Q12).** The bookable predicate changes before S03 ships to users. Stamps already
  written are untouched. #20 and E03-S01 must use the full predicate.
- **Hard to reverse:** stored lifecycle names and states (BC §3); the `connect-create:<row id>`
  idempotency-key format (in flight for 24 h); the supported-country list once accounts exist.
- **Test-only Stripe base URL.** `STRIPE_API_BASE_URL` is accepted only together with test-mode
  keys and only for a loopback host (`localhost`, `127.0.0.1`, `::1`), enforced at startup.
  Any other host, or a live key, is a startup error. A typo therefore cannot send the secret key
  to a remote host.

## 📝 Decisions in play

| Id | How this spec relies on it | Owner (approval) |
|---|---|---|
| R05/D04 | Stripe Connect is the only payout channel; onboarding before the first payout. A country Stripe does not serve reopens D04: `unsupported` mentors in `list` are the founders' trigger to review it | product owner |
| R09/D10 | No automatic refunds; manual compensation for rejected accounts stays in the R18 note | product owner |
| R18/D19 | Founders operate through the CLI and the shared note | product owner |
| D16 | Volume assumption behind the account listing and `--all` caps | product owner |
| D18 | Stamps are never rewritten; the predicate amendment applies forward only (S03 Risks) | product owner |

Q1–Q16 were approved by the product owner on 2026-12-01. Author default, open to override:
audit retention `forever` for the three `connect_account.*` actions. No product-brief decision
is superseded.

## 📝 Testing

- **Unit (100 %):** lifecycle (definition validity, unique (from, to)); `targetStatus`
  (a table over every current state × snapshot class, including "never back to pending");
  snapshot conversion; country list (31 codes, `PL` → `full`); service (start branches, lock
  order, `recordIfBookable` calls, idempotency key, metadata adoption > 23 h, `stripe_unavailable`,
  `applySnapshot` lookup by id or metadata, unknown account, deadline fields, allowlisted
  `disabledReason`, frozen country once `create_requested_at` is set, one-page adoption on
  mentor paths vs ten in the CLI, reset of a `not_created` row with and without an adoptable
  account, `closed` rows skipped, reset refusals and `resource_missing`); config (loopback-only
  `STRIPE_API_BASE_URL`, refused with live keys); routes (redirect targets, link parameters,
  no-store, access, busy mapping, the per-user throttle, plain `<a>` links); readiness; bookability pure and SQL agreement;
  CLI (`main` with injected deps: parsing, formats, caps, exit codes, audit, pool closed in
  `finally`); page copy per state (`render(await Page())`).
- **Fake Stripe (`packages/e2e/src/fake-stripe.ts`).** A Node `http` server implementing exactly
  the endpoints we call: `POST /v1/accounts`, `GET/DELETE /v1/accounts/:id`, `GET /v1/accounts`,
  `POST /v1/account_links`, `POST /v1/accounts/:id/login_links`, `GET /v1/events/:id`. It honours
  `Idempotency-Key`, has a programmable account state, can fail on demand, and has **barriers**
  (a request waits until the test releases it). The app reaches it via `STRIPE_API_BASE_URL`.
  Account Links point at the app's `return_url`, so a browser test "completes" onboarding.
- **Integration (`connect-webhooks.e2e.ts`), the real-DB proofs owed to payments-foundation:**
  - handled `account.updated` → `ready`, one `state_transition` (actor `stripe`), event `processed`;
  - handler failure (fake returns 500 once) → 500, event `failed` with `attempts = 1`, then
    redelivery → 200, `processed`, `attempts = 2`, exactly one transition;
  - fence conflict with barriers: hold B's retrieve, let A fetch `ready` and commit, then release
    B with `restricted`. Assert that B re-observes and re-fetches (fake request log), the final row
    is `ready`, the revision advanced exactly twice, and there is no `failed` row. With
    conflicts on every attempt, B answers 500 and a redelivery converges;
  - user refresh vs webhook on one row with a held `connect_account` row lock (pg), using
    `pg_stat_activity` to prove blocking;
  - concurrent duplicate deliveries: one transition.
- **Browser (`connect-onboarding.e2e.ts`, agent-browser):** mentor picks "not listed" → unsupported
  copy and public page "Not taking bookings right now" → picks `PL` → fake onboarding → return →
  `pending` → webhook → `ready` with "View payouts on Stripe"; restricted copy; `refreshed=busy`
  copy; `pageErrors()` empty. CLI: `list`, `refresh --mentor`, `reset` refusals against the e2e database.

## 📋 Phasing

One release, as with S03 Q14: production Stripe stays unconfigured until all three phases merge.

1. **Phase 1 – Connect integration (#28):** entity, lifecycle, mapping, service core
   (`ensureStripeAccount`, `applySnapshot`, `refresh`), handlers, readiness, fake Stripe and the
   real-DB webhook proofs.
2. **Phase 2 – Mentor onboarding (#18):** page, action, routes, `/mentor` card, bookability amendment, browser e2e.
3. **Phase 3 – Founder CLI, backfill and docs:** `payments:connect`, runbook, capability archive.

## 📋 Implementation Plan

### Phase 1 – Connect integration
1. **Verify Stripe parameters and config.** Against the pinned SDK/API version, confirm the Express
   `controller` parameters, `recipient` vs `full` per country, Account Link and login-link rules, and
   the EEA + UK list; record the result in the journal. Add `STRIPE_API_BASE_URL` to
   `stripe-config.ts` (test keys and loopback hosts only) and the client (`host`/`port`/`protocol`) + tests; update
   `.env.example` and BC §4.
2. **Domain:** `connect-account.ts` lifecycle, `supported-countries.ts`, `target-status.ts` + tests.
3. **Entity + migration** `connect-account` with checks and indexes; entity test; snapshot; e2e
   schema test via `pg` (checks, partial unique, set-null on user delete). Through the real
   service against the e2e database: `unsupported → not_created` with a new country and
   `pending → ready` both commit without a CHECK violation (write order), and a metadata match
   on a non-`not_created` row is ignored.
4. **`ConnectAccountService` core, `ConnectReadiness`, `stripe-account-snapshot.ts`, `connect-errors.ts`**
   + unit tests; register them in `Cradle` (scoped).
5. **Handlers** registered in `WEBHOOK_HANDLERS` (unique pairs) + unit tests.
6. **Fake Stripe + `connect-webhooks.e2e.ts`** (all real-DB proofs above). Record in the journal
   that payments-foundation's owed integration proofs pass.

### Phase 2 – Mentor onboarding
7. **Characterize S03:** freeze the current blocked-free behaviour in
   `mentor-bookability.test.ts` and `mentor-offer.e2e.ts` (green on unchanged code; commit alone).
8. **Bookability amendment:** pure and SQL predicates, agreement fixtures, public-page offer section;
   update the frozen tests to the MODIFIED scenarios.
9. **`start` + `startPayoutSetupAction`**, `recordIfBookable` hooks, audit `connect_account.started` + tests.
10. **Routes** `continue`, `return`, `dashboard` + tests.
11. **Page and `/mentor` card** + `payout-copy.ts` + tests; privacy-notice line.
12. **Browser e2e** `connect-onboarding.e2e.ts`.

### Phase 3 – Founder CLI, backfill and docs
13. **`payments:connect`** (`list`, `refresh`, `reset`), audit actions with retention, scripts (app +
    root), BC §5 + tests; CLI e2e.
14. **Runbook** (`.env.example` comments and the D19 note): subscribe the Connect endpoint to
    `account.updated` and `capability.updated`, then run `payments:connect -- refresh --all` once.
    This is the backfill owed to payments-foundation: Connect accounts exist only through this
    story, so any account event that arrived before the handlers shipped is covered by re-reading
    every account. Earlier `ignored` rows stay ignored.
15. **Archive** the Delta into `.ai/specs/capabilities/payout-onboarding.md` and `mentor-offer.md`;
    move this spec to `implemented/`; add the `Superseded by` line to S03 (done with this spec).
