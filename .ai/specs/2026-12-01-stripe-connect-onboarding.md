# Stripe Connect onboarding: a mentor becomes ready for payout (E02-S04)

Status: reviewed design; go for implementation after prerequisites (2026-12-01 cross-spec review).
The original draft was no-go; fixes and verification gates are recorded in
`.ai/analysis/pre-implement-2026-12-01-stripe-connect-onboarding.md`. Q1–Q16 remain the product decisions;
Q17–Q24 settle the review's product consequences (product owner, 2026-12-01).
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
| Q5 | Supported countries | **EEA + UK** (EU 27, Iceland, Liechtenstein, Norway, United Kingdom). This is the product country policy, not a guarantee of Stripe eligibility or fees (Q18, Q19). Others are `unsupported`. Widening later is additive. |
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

**Post-review decisions (product owner, 2026-12-01, after review 346a6df).** Stripe's
[cross-border payouts](https://docs.stripe.com/connect/cross-border-payouts) page forbids
cross-border payouts to `recipient`-agreement accounts, and the
[service agreement](https://docs.stripe.com/connect/service-agreement-types) cannot be changed
once accepted. The original draft's `recipient` for non-PL countries was therefore wrong, and
the original Q5 rationale ("no cross-border payout fee") was unverified: Stripe's PL Connect
pricing lists cross-border payouts "from 0.25%" without per-country rates.

| # | Question | Decision |
|---|---|---|
| Q17 | Service agreement | **`full` for all supported countries, PL included.** Each mentor accepts Stripe's Connected Account Agreement and has a direct Stripe relationship. `recipient` + Global Payouts is a different product outside Q2 and needs its own spec. |
| Q18 | Q5 without the fee rationale | **EEA + UK stands regardless of fees.** Stripe's confirmation of cross-border and currency-conversion pricing for the PL platform becomes a **pre-live gate** next to the accountant/DAC7 gate (Q7); bad pricing reopens Q5 then. The platform pays these fees (`fees.payer = application`); their effect on the mentor's share is #22/D11. |
| Q19 | A supported country Stripe cannot serve | **Narrowing is pre-approved before any live-mode account exists:** Phase 1's country check may remove countries Stripe does not confirm for the PL platform; implementation records it in the journal and reports it to the product owner. Widening, and any change once a live account exists (it would block mentors under Q12), comes back to the product owner. |
| Q20 | Ever-ready account that Stripe no longer has | **Founders may `reset` an ever-ready row only when Stripe confirms the account is missing** (nothing to delete, no balance at Stripe). Until reset the mentor stays bookable with payouts held (Q6). Ready → `rejected` with an existing account stays a manual case with Stripe support (`ever_ready` refusal). |
| Q21 | D18 and blocked mentors | **D18 unchanged.** A mentor approved while `unsupported`/`rejected` starts the window without a stamp and counts as a miss; `unsupported` rows in `list` remain the founders' trigger to reopen D04. |
| Q22 | Mentor copy for `connect_adoption_needed` | **"We couldn't finish setting up your payout account. Please contact the founders."** "Try again in a few minutes" is kept only for genuine Stripe outages (`stripe_unavailable`). |
| Q23 | Closing #18 | **Close #18 when its three phases ship; #18 AC2's payout-held proof moves explicitly into #22's acceptance criteria** (one comment on each issue at that time). #18 does not stay open waiting for #22. |
| Q24 | Audit retention | **`forever`** for `connect_account.started/refreshed/reset` (approves the former author default). |

## 📝 Dependencies

- ⛔ **E01 Phase 2/4**: guards, `CurrentActor`, `Clock`, `AuditLog`, request scope and the `tsx` CLI pattern.
- ⛔ **S02 + S03 implemented**: `withMentorLock`, `MentorBookability`, `/mentor`, the public mentor page.
- ⛔ **Payments foundation, both phases**: `LifecycleService`, `state_transition`, webhook processor
  and registry, `StripeReconciliationService` (`observe`/`advance`/`reconcile`), Stripe config and client.
- Not needed: #20. Live keys stay refused until #20's spec lifts the guard, so this story runs in
  test mode end to end, and real mentors onboard only after #20 is live (S03 Q15 batch gate).
- **Unblocks:** #20 (the bookability check now includes "payout not blocked"; see Consumer
  obligations) and #22 (reads `ready`).

## 📝 Scope and compatibility

Owns #18/#28: account creation/recovery/deletion for Q13, hosted links, readiness mapping,
Connect handlers, CLI/backfill, and the **approved Q12** forward-only bookability amendment.
No Checkout, booking records, fee calculation, funds transfer, payout queue, compensation,
refund, payment dispatcher or monetary snapshot implementation. Domain-foundation Money,
operator settings and immutable booking snapshots are unchanged.

Payments-foundation contract 5's literal “no Stripe write ... enters #18” is narrowed only for
Q2/Q4/Q13's onboarding account/link/delete calls; its money-operation mechanism stays #20/#22.
Contract 6's old payout-free predicate is superseded only by Q12; S01/S02 approval windows,
S03 two-hour boundary, invitation selection, sticky stamps, outcome partition, capacity and
threshold five are preserved. #20 already depends on #18: its release must include this amended
predicate before S03's batch-1 gate (S02 + S03 + #20) is satisfied. That is an implementation
prerequisite, **never a requirement that a mentor complete Connect before booking**.

BC surfaces × phases: Phase 1 adds entity/checks/migration/snapshot and scoped Cradle entries
(§1/§3); Phase 2 adds guarded routes and updates internal S03 consumers (§1/§2); Phase 3 adds CLI
and documented optional test env (§4/§5). §6 configs, exports, existing health routes, ORM setup
and scripts are preserved in all phases. No applied migration edits. Update all pure/SQL
isBookable callers in the amendment PR; give the new pure payoutBlocked input an optional false
default for one release per BC §1, with production consumers passing the explicit value. All
services depending on em, including amended MentorBookability→ConnectReadiness, stay scoped;
no reverse dependency from ConnectReadiness into MentorBookability.

## 📝 Issue acceptance and phase gates

| Source | Observable oracle | Owner / exit gate |
|---|---|---|
| #28 create/read | Test-mode Express account created with full agreement; fresh retrieve maps status | Phase 1, SDK/API test-mode smoke plus fake/DB tests; record account/platform mode and API version without secrets |
| #18 AC1 | Fetched payable account produces ready, first_ready_at and exactly one verify transition | Phase 1 real-handler test; Phase 2 mentor browser flow |
| #18 AC2 / #22 no Connect | Absent/other-mode/unconfigured/non-ready/reset-pending local readiness never reports ready | Readiness matrix here; **actual first-payout held/not sent integration test moves to #22's acceptance criteria (Q23)**; #18 closes when its phases ship |
| #18 AC3 | Unsupported choice sends no Stripe create, blocks bookability and readiness; corrected choice unblocks | Phase 2 browser and transactional stamp tests |
| Foundation contract 7 | Handler failure/redelivery, held-DB race, fenced conflict/retry, reviewed refresh and complete capped backfill | Phase 1 race tests + Phase 3 CLI/backfill proof |

Phase 1 exits only with pinned SDK/controller/full-agreement validation and its real-DB tests.
A fake proves app behavior, not Stripe eligibility: test-mode smoke against the configured Polish
platform must succeed for PL and a supported cross-border country, and every advertised country
must be checked against Stripe's current country/capability support before release; Q19 governs
any country Stripe does not confirm. Phase 2 exits
with all amended S03 fixtures and browser tests passing. Phase 3 exits with CLI crash/retry,
audit and multi-pass backfill tests and the runbook. All phases require lint/typecheck/build/
100% unit coverage; UI/route/DB phases require integration. Apart from Q19's pre-approved
narrowing, no implementation/API compatibility failure may be silently recorded in the journal as
permission to change a product decision.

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
and fence for remote observations. Local create/reset intents are checked again under row locks
before any snapshot effect; they are not remote observations. `MentorBookability` (S03) and #22 read status only through `ConnectReadiness`.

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
| `reset` | `not_created`, `onboarding`, `pending`, `restricted`, `rejected` | `closed` | founder CLI (never ready, or ever-ready with a confirmed missing account, Q20) |

Initial `not_created`; `closed` is terminal. Every (from, to) pair maps to exactly one transition,
so `applySnapshot` derives the name from (`current`, `target`). A unit test asserts that
uniqueness. `PAYOUT_BLOCKED_STATES = ["unsupported", "rejected"]` (Q12).

### `targetStatus(current, s, everReady)` (pure)

`AccountSnapshot = { id, metadataRowId, country, detailsSubmitted, payoutsEnabled, transfers:
"active" | "pending" | "inactive" | "absent", pastDueCount, currentlyDueCount, currentDeadline:
Date | null, disabledReason: string | null }`. `country` is the fetched ISO country and is checked
against the frozen local country before attachment. `everReady = firstReadyAt !== null`.
The loader returns `AccountObservation = { kind: "account", snapshot: AccountSnapshot } |
{ kind: "missing", accountId: string }`; a deleted SDK object or a confirmed `resource_missing`
becomes `missing`. Authentication, permission, timeout and other API errors throw, never become missing.
Rules in order:

1. `current ∈ {unsupported, rejected, closed}` → `current` (no account, founder-only, or
   terminal). `not_created` never reaches this function: `applySnapshot` first moves it by
   `account_created`, then evaluates it as `onboarding`.
2. `disabledReason` starts with `rejected.` → `rejected`.
3. `transfers = "active"` ∧ `payoutsEnabled` ∧ `pastDueCount = 0` → `ready` (Q16). Currently
   due items with a future deadline keep `ready` and drive Q14's soft notice.
4. `¬detailsSubmitted` → `onboarding` if current is `onboarding`, else `restricted`.
5. `currentlyDueCount > 0` or `pastDueCount > 0`, or `disabledReason` set and not one of `requirements.pending_verification`
   / `under_review` → `restricted` (Stripe needs something from the mentor).
6. `everReady` → `restricted` (no longer payable; once observed ready, the mentor is never
   shown "checking your details" again, including `ready → restricted → …`).
7. Otherwise → `pending`: details submitted, nothing due from the mentor, Stripe verifying
   (Q16). This includes `restricted → pending` only for an account never observed ready.

Rule 3 precedes actionable-requirement rules: an account still payable remains ready even
with currently due items. A null deadline never becomes a fabricated date: show “Stripe needs
more information” with Continue; show the dated soft notice only when a deadline exists.
`requirements.pending_verification` / `under_review` alone mean pending only with no due items
and no previous ready observation. The rejection rule precedes readiness even for inconsistent fixtures.

The `targetStatus` test table covers each rule from every non-terminal state, including
`pending_verification` from `onboarding`, `pending` and `restricted`, with both everReady values.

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
  - Before HTTP, freshly read the persisted intent. Require not_created, null Stripe id,
    create_requested_at set, supported frozen country and no reset marker. Already linked →
    skip create; closed/reset-pending → stop. A stale caller-supplied row never authorizes POST.
  - `stripe.accounts.create({ country, controller: { stripe_dashboard: { type: "express" },
    fees: { payer: "application" }, losses: { payments: "application" },
    requirement_collection: "stripe" }, capabilities: { transfers: { requested: true } },
    tos_acceptance: { service_agreement }, metadata: { devmentor_connect_account_id: row.id } },
    { idempotencyKey: "connect-create:" + row.id })`.
  - `service_agreement = "full"` for every supported country (Q17). Stripe's current
    [cross-border Connect guidance](https://docs.stripe.com/connect/cross-border-payouts)
    excludes recipient agreements from this flow; recipient/Global Payouts is outside Q2.
    Step 1 verifies the controller/capability combination with the foundation's installed SDK,
    pinned API and test-mode platform. No email, name or business type is prefilled (Q7).
  - Re-read the row under `FOR UPDATE` in one transaction; verify mode, frozen country,
    metadata row id and returned account id. If reset is pending or the row is closed, do not
    attach or transition; reset owns cleanup of the already known account. For `not_created`
    with no id, set/flush the id and transition `account_created`. If the same id is already
    linked in onboarding/pending/ready/restricted/rejected, do nothing: do **not** invoke
    `account_created`, because the foundation's unchanged result covers only its exact target.
    A different id is an identity error, not a successful resume.
  - The create response establishes identity only. Initial readiness is read via `refresh`
    using observe → retrieve → fenced apply; never apply readiness from the create response.
  - Stripe idempotency keys expire after 24 hours. When `create_requested_at` is older than 23
    hours, look for an account whose `metadata.devmentor_connect_account_id` equals the
    row id and adopt it; **never issue a new create with the expired/near-expiry key**. **Mentor paths** read one page (`limit: 100`, within the 10 s budget); if
    it is not found and Stripe reports more pages, they fail `connect_adoption_needed` (Q22
    copy, not `stripe_unavailable`) and log it rather than risk a duplicate. **CLI** `refresh` pages
    through up to 10 pages. Missing after the cap or a complete scan → `connect_adoption_needed`,
    exit/fail without creating or closing the row. Multiple matches → identity error, no adoption.
    Founders investigate in Stripe/support and retry refresh; a negative list result cannot prove
    that a timed-out create never happened. The cap is not a completeness assumption about D16.
  - A Stripe error → StripeUnavailableError (stripe_unavailable, 503). A still-unlinked row
    stays not_created; a webhook may already have advanced it. The next Continue re-reads the
    row and uses the same-key/adoption policy rather than creating for an already linked row.
- **`applySnapshot(tx, observation, by)`** (the `apply` half of every refresh), inside the
  foundation's fenced transaction:
  0. Resolve the observation by account id, or (account observations only) metadata row id.
     Acquire **User before connect_account** when the row still has a user; re-read identity,
     mode, country, state and reset marker after locking. Metadata adoption is allowed only
     for `not_created`, null Stripe id, a non-null create intent and exact frozen country/mode.
     Unknown/mismatched accounts log `connect_account_unknown` and have no effects. A known
     closed row or reset-intent row has no ordinary snapshot effects; the reset eligibility
     callback alone may apply a fenced payable observation before delete_requested_at exists.
     Never acquire invitation locks after User. User serialization ensures a rejection cannot
     commit between S03's bookability read and its D18 stamp. Deleted-user rows lock only themselves.
  1. A `missing` observation for an active known account is **not** a benign readiness no-op.
     Store `disabled_reason = other`, clear due fields, and transition onboarding/pending/ready
     to restricted (restricted/rejected stay there). Keep id and first_ready_at for operator
     recovery. `ConnectReadiness` is not_ready/blocked; log `connect_account_deleted`, CLI reports
     `account_missing` (founders may reset it, Q20), and mentor copy asks them to contact the founders. This is still a
     committed reconciliation; authentication failures instead roll back and return 500/503.
  2. For an account observation, set/flush the Stripe id before `account_created` if still
     `not_created`. Derive `target = targetStatus(row.status, snapshot, first_ready_at !== null)`.
     Set/flush first_ready_at before verify when needed; invoke a transition only when target
     differs from the locked current state.
  3. Always store details_submitted, requirements_due_by = currentDeadline and requirements_due =
     currentlyDueCount > 0 OR pastDueCount > 0. Store disabled_reason as an exact allowlisted
     value (`requirements.past_due`, `requirements.pending_verification`, `under_review`,
     `rejected.fraud`, `rejected.terms_of_service`, `rejected.listed`, `rejected.other`, `other`, or null);
     unknown rejected.* codes map to rejected.other for storage while still mapping to rejected.
     Unknown non-rejection codes map to other. Explicitly update updated_at even when state is
     unchanged so capped backfill passes progress. Use ctx.now / one captured now for all writes.
  An `InvalidTransitionError` cannot occur for a mapped target. If it does (a lifecycle bug), it
  rethrows, as payments-foundation consumer contract 3 requires.
- **`refresh(row, by)`** = `stripeReconciliation.reconcile(() => retrieve(row.stripeAccountId),
  (tx, observation) => tx.scope.cradle.connectAccountService.applySnapshot(tx, observation, by),
  { deadline })`. The notation tx.scope means the foundation's transactional-scope adapter,
  not a new EM API: lifecycle, audit and dependent services use that same transactional EM. It is used by the return route
  (`by = user`) and the CLI (`by = cli`). Closed rows and never-requested rows are skipped. A not_created row with a create intent
  first runs ensureStripeAccount (same-key retry before 23 h; adoption only afterwards), then
  retrieves through reconcile. Pending-reset rows report reset_pending without refreshing. Exhausted
  conflicts → `ReconciliationConflictError`.
- **`reset(row, osUser)`** (CLI, Q13), a recoverable delete with a durable reset intent:
  1. Before external deletion, `withMentorLock` re-reads the active current-mode row under lock.
     Refuse unsupported/closed. A row with first_ready_at takes the **ever-ready missing path**
     below instead of steps 2–3. If create_requested_at exists
     but the Stripe id is missing, refuse `creation_incomplete`: run refresh/ensure to resolve
     creation first, then retry reset. A concurrent in-flight create therefore cannot be orphaned
     by closing its row. A never-requested local not_created row can close without HTTP.
     For a known id set/flush reset_requested_at and a new reset_intent_id once and commit. Every start/continue/attach
     and snapshot apply rechecks this marker under lock; no new create, attachment or readiness
     ordinary write is allowed while it is set. The fenced eligibility callback below is the only
     pre-delete exception. ConnectReadiness remains blocked for rejected and otherwise not_ready
     during reset.
  2. Reconcile the known account through the foundation's observe/retrieve/fenced transaction.
     This reset-eligibility callback uses the transactional scope, locks User then account and
     rechecks the **same reset intent**, id and first_ready_at. A cleared/replaced intent stops
     this runner; it cannot delete. If delete_requested_at is already set, no runner may clear
     reset or apply new readiness: deletion may already be in flight. Resume step 3 instead.
     Otherwise, a fetched payable account atomically clears reset_requested_at/reset_intent_id,
     sets/flushes first_ready_at and transitions verify from onboarding/pending/restricted using
     the same fresh observation and fenced transaction. If the locked state is rejected, preserve
     that sticky state and record only the first-ready evidence: rejected → ready is not legal.
     Here first_ready_at records the first observed payable snapshot, also protecting a previously
     rejected account rehabilitated at Stripe from deletion; it need not imply a local verify row. Return ever_ready **after commit**, never throw and roll back that
     readiness. For missing/nonpayable observations set/flush delete_requested_at = now and
     commit a delete-authorized result. A discarded or failed fetch never authorizes deletion.
  3. Outside transactions, DELETE only for the committed same intent with delete_requested_at.
     Confirmed resource_missing counts as already deleted. Stripe may refuse a non-zero balance
     even for a locally never-ready account: report it, keep the intent, no money moves.
     withMentorLock then re-reads that same row/id/intent, transitions reset → closed, and calls
     recordIfBookable with the same tx and now. Audit connect_account.reset in that transaction.
     A second reset resumes the same intent; no replacement account is created by reset.
  **Ever-ready missing path (Q20).** No reset intent and no DELETE. Retrieve the known id through
  reconcile; the fenced callback (User then account locks, same id and mode re-read) proceeds only
  for a `missing` observation (deleted object or confirmed `resource_missing`; auth/permission/
  timeout errors fail). It applies the missing observation as in `applySnapshot` step 1 (ready
  → restricted; restricted/rejected stay) and then transitions reset → closed, calls
  recordIfBookable and audits `connect_account.reset` with `{ everReady: true, accountMissing:
  true }`, all in that transaction. A deleted Stripe account cannot return, so no further fence
  is needed. An existing account (any state, including rejected) refuses `ever_ready` and
  commits nothing beyond the ordinary fenced snapshot apply. first_ready_at stays on the closed
  row; the mentor then starts again with a new row, and any held payouts are #22's to route.
  A failed/ambiguous delete leaves both durable markers for retry (exit 1); the page explains
  that founders are resetting the account. A crash after delete resumes with resource_missing
  and completes the local transaction. Once delete_requested_at exists, concurrent runners
  cannot cancel the intent, even if a later retrieve is payable. Before that boundary, a payable
  observation commits first_ready_at and prevents all runners from deleting. Intent identity is
  reset_intent_id, a UUID generated once when reset_requested_at is first set, not a timestamp.
  This serializes **local** ever-ready observations with reset; Stripe can change after retrieval
  and offers no atomic retrieve-and-delete guarantee. Any balance/support remediation belongs
  to #22/R18. No transfer/refund is attempted here.

### Webhook handlers (Connect source)

`account.updated` and `capability.updated` share `load(meta)`:
`account.updated` requires objectId = accountId; `capability.updated` uses accountId (objectId
names the capability, such as transfers, not an account). Retrieve the parent account with `accounts.retrieve(meta.accountId)`
from the platform (no `stripeAccount` header), converted by `stripe-account-snapshot.ts`. `apply`
calls `applySnapshot(ctx.scope …, snapshot, { kind: "stripe", eventId })`. The processor's fence
and in-request retry (payments-foundation Q12) cover overlapping deliveries. Dashboard: subscribe
the Connect endpoint to exactly these two types.

### `ConnectReadiness` (scoped, read-only)

`status(userId, tx?): Promise<"ready" | "not_ready" | "blocked" | "unavailable">`, for the current mode
(`unavailable` when Stripe is unconfigured). `ready` ⇔ active row status `ready` and reset_requested_at null. Missing/closed/other-mode
rows return not_ready; pending reset returns not_ready except for blocked states. `blocked` ⇔ active row status in
`PAYOUT_BLOCKED_STATES`. `status(userId, tx)` accepts the caller's transactional scope/EM; it never opens a separate
transaction or resolves the root container. #22 uses that scope and still re-checks the live
capability at its recoverable operation boundary (payments-foundation contract 5). This cached
local status is not proof that a transfer succeeded or that Stripe has not changed since the fetch.

### Bookability amendment (S03, Q12)

- Pure `isBookable({ profilePublic, hasPrices, slots, payoutBlocked }, now)` requires `¬payoutBlocked`.
- SQL `isBookable(tx, userId, now)` adds `NOT EXISTS (SELECT 1 FROM connect_account WHERE
  user_id = $1 AND livemode = $mode AND status IN ('unsupported','rejected'))` with `$mode =
  config.livemode`. **When Stripe is unconfigured, the clause is omitted** and `payoutBlocked`
  is false in both forms, matching `ConnectReadiness = unavailable`. The shared-fixture test
  asserting that the SQL and pure forms agree gains blocked and unconfigured cases.
- New `recordIfBookable` hooks: `start` (`choose_supported`) and `reset`. Both run in
  `withMentorLock`. Transitions into a blocked state only make a mentor less bookable, so they
  need no stamp hook, but **do take User before connect_account** in applySnapshot, to serialize
  the predicate with S03's stamp transaction. No network call runs under these locks.
- Stamps already written are never changed. Public **offer visibility** is isPublic AND not payoutBlocked: retain S03's stored prices
  even when zero slots are offerable. E03-S01's list and #20 booking use full isBookable. They
  share the payoutBlocked subpredicate, not the entire public-page visibility predicate. **#20 must evaluate the full `isBookable`**, not only `isOfferable`, inside
  its booking transaction (backlog note).

### Routes and actions

| Entry | Access | Behaviour |
|---|---|---|
| `startPayoutSetupAction` | `mentor.workspace` | input `country`: one of the 31 codes or `"other"`. Redirect as above, or `fail(validation_error \| already_started \| stripe_unavailable \| connect_adoption_needed \| stripe_not_configured \| busy)` |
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

**Request budgets and lock errors.** One absolute 10 s deadline starts at route entry, shared
by ensure/create, initial refresh and link minting; SDK calls use min(3000 ms, remaining budget),
zero SDK retries. Do not start another HTTP call if it cannot fit; resume the persisted intent on
retry. The Connect apply adds a User lock to foundation's event/fence/subject waits: cap each
wait at min(1 s, remaining budget), with transaction statement/query cancellation bounded by
that same deadline, rather than assuming four full waits fit the foundation's three-wait formula.
Reset/CLI use a separate 10 s per-account stage budget; paginated adoption permits at most ten
3 s requests (30 s plus bounded SQL), printing adoption_needed when capped. Restore SET LOCAL
on success; a statement timeout/55P03 rolls back before any further SQL. MentorBusyError,
LockTimeoutError and exhausted reconciliation conflict map to busy copy on mentor paths;
webhooks return 500 and CLI exits 1 with an allowlisted code. No nested withMentorLock inside
reconcile: remote apply uses the existing transaction and User→account locks, while local
start/reset use withMentorLock's transaction. The retry helper never retries Stripe writes.

## 📝 Data Model

| Entity (table) | Fields | Constraints / notes |
|---|---|---|
| `ConnectAccount` (`connect_account`) | `...baseProperties`, `user` → User? (FK **on delete set null**, Q11), `livemode` bool, `country` char(2)?, `stripeAccountId` text?, `...lifecycleProperties(connectAccountLifecycle)` (`status`, `statusChangedAt`), `createRequestedAt` timestamptz?, `resetRequestedAt` timestamptz?, `resetIntentId` uuid?, `deleteRequestedAt` timestamptz?, `detailsSubmitted` bool default false, `firstReadyAt` timestamptz?, `requirementsDue` bool default false, `requirementsDueBy` timestamptz?, `disabledReason` text? | Partial unique (`user_id`, `livemode`) `WHERE status <> 'closed' AND user_id IS NOT NULL`; unique `stripe_account_id`. CHECKs: status set (lifecycle); `country ~ '^[A-Z]{2}$'` when not null; `status = 'unsupported'` ⇒ `country IS NULL AND stripe_account_id IS NULL AND create_requested_at IS NULL`; `create_requested_at IS NULL OR country IS NOT NULL`; `stripe_account_id IS NOT NULL OR status IN ('not_created','unsupported','closed')`; `status <> 'ready' OR first_ready_at IS NOT NULL`; `reset_requested_at IS NULL OR stripe_account_id IS NOT NULL`; `(reset_requested_at IS NULL) = (reset_intent_id IS NULL)`; `delete_requested_at IS NULL OR reset_requested_at IS NOT NULL`; `disabled_reason` in the allowlist. Index (`status`) for `list`. |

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
| `npm run payments:connect -- list [--status <s>] [--limit N]` | Current-mode rows when configured; both modes when unconfigured, with an explicit `mode=test/live` column (limit 1–500, default 100), newest `statusChangedAt` first: `mentor@example.com PL ready since=2026-12-03 due=- acct_…` (`deleted-user` when `user_id` is null; `due=<date>` when requirements are due). `No accounts.` when empty. Exit 0. Works without Stripe configured |
| `npm run payments:connect -- refresh --mentor <email> \| --all [--before <ISO instant>]` | Refreshes active rows, including unresolved create intents via ensure/adoption (`--all`: at most 500 with updated_at < cutoff, oldest updated_at then id; closed rows skipped). Default cutoff is run start; print it and use the same --before value on subsequent passes. Reject future/invalid cutoffs. Successful refresh updates updated_at >= cutoff; pending-reset/failed rows remain reported as unresolved. Pending resets report reset_pending and require reset to resume; they are not counted as refreshed. Prints `acct_… ready (was pending)` / `unchanged` / `busy` / `failed code=…` per account. Audit `connect_account.refreshed` once per run with counts (and the row id for `--mentor`). Print selected/remaining counts; repeat capped passes with that same cutoff until remaining=0, stopping for failed/unresolved accounts. Exit 1 if any account failed or was busy/reset_pending; unconfigured → exit 1 `stripe_not_configured` |
| `npm run payments:connect -- reset --mentor <email>` | Q13 reset; prints `Reset acct_…: closed`. Refusals: `ever_ready` (an existing ever-ready account; a confirmed missing one is reset, Q20), `not_found`, `nothing_to_reset`, `creation_incomplete`, `account_missing`, `connect_adoption_needed`. Exit 1 |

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
| `unsupported` | "Stripe can't pay you through DevMentor in your country yet, so mentees can't book you for now. Please contact the founders if you need help." | "I picked the wrong country": the same form |
| `not_created`, `onboarding` | "Finish setting up payouts on Stripe." | "Continue on Stripe" |
| `pending` | "Stripe is checking your details. This can take up to a few days." | "View payouts on Stripe" |
| `ready` | "You're ready to be paid out." Plus, when requirements are due: "Stripe needs more information by ‹date›." | "View payouts on Stripe"; "Continue on Stripe" when due |
| `restricted` | "Stripe needs more information before you can be paid. Your payouts are held until then." | "Continue on Stripe", "View payouts on Stripe" |
| `rejected` | "Stripe can't work with this account, so mentees can't book you for now. Please contact the founders." | none |
| Stripe unconfigured | "Payout setup isn't available yet." | none |

- Pending reset overrides normal controls: “The founders are resetting your payout account.
  Please contact them if you need help.” No Stripe links or country form. Missing active account:
  “Your Stripe account could not be found. Please contact the founders.” No misleading Continue link.
  Show View payouts only when details_submitted is true, for every state (Q9).
- Flash messages: `?refreshed=1` → none (the state speaks); `?refreshed=busy` → "Stripe is still
  updating your account. Refresh this page in a moment." (payments-foundation Q12);
  `?error=stripe_unavailable` → "Stripe isn't responding. Please try again in a few minutes."
  `?error=connect_adoption_needed` → "We couldn't finish setting up your payout account. Please
  contact the founders." (Q22). Mentor paths that log `connect_adoption_needed` redirect with
  this code instead of `stripe_unavailable`; the action fails with it too.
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
- WHEN a never-ready submitted account has `disabled_reason = requirements.pending_verification`, no currently due or past-due items, and is not yet payable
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
account that never became ready or that Stripe confirms no longer exists, with an audit event per run.

##### Scenario: Reset refused after ready
- WHEN `reset` names a mentor whose account was ever ready and still exists at Stripe
- THEN it exits 1 with `ever_ready` and nothing changes at Stripe or in the database

##### Scenario: Reset of a vanished account that was ready
- WHEN `reset` names a mentor whose account was ever ready and Stripe confirms it no longer exists
- THEN the row is closed without a Stripe delete, one `connect_account.reset` audit is written,
  and the mentor can start payout setup again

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
- WHEN a mentor prepared prices and an offerable slot, has no blocked current-mode payout account, and a founder approves the profile at A
- THEN `publish_window_started_at = first_bookable_at = A`

##### Scenario: Approval while payout blocked
- WHEN a mentor with an unsupported current-mode account, prices and an offerable slot is approved at A
- THEN publish_window_started_at = A and first_bookable_at remains null; changing to PL at T stamps T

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
| Webhook arrives before `ensureStripeAccount` commits | Fenced apply adopts the matching intent and can reach ready; later attachment re-reads the same id and skips account_created in every later state. |
| Crash after Stripe created the account | Row stays not_created; retry reuses the key only before 23 h, otherwise adoption is required and no new create occurs. |
| Account Link expired or reused | Stripe sends the mentor to `refresh_url` (`/continue`), which mints a new link. |
| Mentor returns but Stripe is slow | `pending`; the webhook moves them later. |
| Fence conflict three times on return | `?refreshed=busy` copy; no write; the webhook or a reload converges. |
| Stripe down | Start/continue → `stripe_unavailable` copy; webhook → foundation failure path (500, retry, `list`). |
| Stripe rejects (fraud or terms) | `rejected`: not bookable, payouts blocked; founders see it in `list` and may `reset` (never-ready) after talking to the mentor. |
| A ready mentor is later rejected | `rejected`; `reset` refuses (`ever_ready`). Founders handle any held money by hand under R18/D19 with Stripe support. |
| A ready mentor's Stripe account disappears | Next observation → `restricted`, bookable, payouts held, "contact the founders"; `reset` confirms the account missing and closes the row (Q20); the mentor starts again. |
| Role revoked | Page and routes return 403; the row stays (Q11); `list` still shows it. Re-grant resumes at the same state. |
| User deleted | `user_id` null; `list` shows `deleted-user`; the account at Stripe is untouched (#32). |
| Account created in the Stripe Dashboard by hand | Unknown to us; events log `connect_account_unknown` and are processed with no effect. |
| Test-mode row after #20 goes live | Ignored (other mode); the mentor sees "No row" and onboards in live mode. |
| User refresh races a webhook on the same row | Fence plus row lock: one commits, the other re-fetches. Tested with a held pg transaction. |
| Founder reset races a ready refresh | User/account locks decide the winner: committed first_ready_at refuses reset before HTTP; committed reset intent prevents the stale refresh from writing readiness. A fresh payable retrieve cancels deletion and runs fenced refresh. |
| Country list changes | Adding a country is a code change only. Removing one leaves existing accounts alone; a removal needs its own decision. |
| Stripe unconfigured (dev, sandbox) | The page says "not available yet"; nothing is blocked (clause omitted); `list` still works. |
| Create timed out but Stripe made the account | `create_requested_at` froze the country; the retry reuses the key or adopts by metadata. A later "other" is refused (`already_started`). |
| Events for a deleted (reset) account | Missing closed/reset-intent rows have no snapshot effects; missing active rows become non-ready with operator recovery. refresh --all skips closed rows. |
| Reset while create HTTP is in flight | Missing local id + create intent → creation_incomplete before deletion/close; creation resumes, then reset can retry. |

## 📝 Risks & Impact Review

- **Platform liability (Q2).** Separate charges and transfers make the platform responsible for
  refunds, chargebacks and negative balances. #20/#22 must design for it; no automatic refunds (R09).
- **Pre-live legal gate (Q7).** DAC7 seller reporting and the tax treatment of mentor payouts go to
  the accountant with domain-foundation Q11, before #20 lifts the live-key guard. This spec stores
  no tax data.
- **Pre-live pricing gate (Q18).** Stripe confirms cross-border and currency-conversion payout
  pricing for the PL platform before #20 lifts the live-key guard; unacceptable pricing reopens Q5.
- **Stripe parameters.** The `controller` / `service_agreement` combination is verified against the
  pinned API version in Step 1. Full agreements are required for the selected Connect cross-border
  flow; do not substitute Global Payouts or widen the approved country policy.
- **S03 amendment (Q12).** The bookable predicate changes before batch 1 and #20 go live. Stamps already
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

Q1–Q24 were approved by the product owner on 2026-12-01 (Q24 approves audit retention
`forever` for the three `connect_account.*` actions). D18 is explicitly unchanged (Q21).
No product-brief decision is superseded.

## 📝 Testing

- **Unit (100 %):** lifecycle (definition validity, unique (from, to)); `targetStatus`
  (a table over every current state × snapshot class, including "never back to pending");
  snapshot/missing conversion; country list (31 codes, every code → full); service (start branches, lock
  order, `recordIfBookable` calls, idempotency key, metadata adoption > 23 h, `stripe_unavailable`,
  `applySnapshot` lookup by id or metadata, unknown account, deadline fields, allowlisted
  `disabledReason`, frozen country once `create_requested_at` is set, one-page adoption on
  mentor paths vs ten in the CLI, reset of a `not_created` row with and without an adoptable
  account, `closed` rows skipped, reset refusals and `resource_missing`, ever-ready missing reset
  closes with one audit and an ever-ready existing or rejected account refuses `ever_ready`,
  `connect_adoption_needed` mapped to its own mentor copy); config (loopback-only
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
- **Additional deterministic proofs (Phase 1/2/3 as applicable):**
  - hold create response; webhook adopts metadata and reaches ready; release create, assert same id,
    one account_created and one verify history entry, no invalid_transition;
  - hold create while reset runs, assert creation_incomplete and no DELETE/no closed row; then
    release create and retry reset, assert the known account is deleted exactly once;
  - ready-refresh commit first → reset ever_ready before DELETE; reset-intent commit first →
    held stale ready snapshot cannot set first_ready_at; crash after DELETE then reset retry closes;
  - reset on a previously rejected row with a newly payable Stripe snapshot stores first_ready_at,
    keeps rejected, refuses ever_ready after commit and never invokes illegal verify/DELETE;
  - concurrent resets: hold A’s DELETE after delete_requested_at commits, let B retrieve payable,
    assert B cannot clear intent/write ready; reverse order commits first_ready_at and no DELETE;
    replacing/clearing an intent before a stale runner authorizes deletion stops that runner;
  - hold User lock in a slot/approval writer, prove blocked apply waits with pg_stat_activity;
    commit stamp then rejection (sticky stamp), and reverse ordering (rejection then no stamp).
    Test unblocking and stamp rollback in the same transaction, plus blocked approval's window;
  - currently_due > 0, no disabled reason, not payable → restricted with Continue; same fields
    with payable flags → ready; ready→restricted→verification stays restricted (everReady);
    pending_verification + no due + never ready → pending. Null deadline renders no fabricated date;
  - active ready account missing → restricted/not_ready and operator copy; closed missing → no
    effects; permission failure → failed retry, not a missing-account success;
  - capability.updated retrieves meta.accountId, not capability objectId; other-mode events have
    foundation's no-effect acknowledgement; metadata/country/id mismatch never attaches;
  - >500 active rows, unchanged refreshes, stable updated_at/id order: repeated CLI passes with a fixed --before cutoff reach remaining=0 and cover
    every row; no-id intents are attempted, busy/unresolved rows are counted, closed rows skipped;
    unconfigured list includes both modes. Exercise adoption's cap/zero/multiple-match outcomes.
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
   `controller` parameters, `full` agreement for all supported countries, Account Link and login-link rules, and
   the EEA + UK list; record the result in the journal. A country Stripe does not confirm is
   removed under Q19 and reported to the product owner. Add `STRIPE_API_BASE_URL` to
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
    `account.updated` and `capability.updated`, then run `payments:connect -- refresh --all`, repeating with its printed --before cutoff
    until remaining=0 and investigating any unresolved rows.
    This is the backfill owed to payments-foundation: Connect accounts exist only through this
    story, so any account event that arrived before the handlers shipped is covered by re-reading
    every account. Earlier `ignored` rows stay ignored.
15. **Archive** the Delta into `.ai/specs/capabilities/payout-onboarding.md` and `mentor-offer.md`;
    move this spec to `implemented/`; add the `Superseded by` line to S03 (done with this spec).
