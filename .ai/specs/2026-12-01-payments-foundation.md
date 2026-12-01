# Payments foundation: lifecycle helper and Stripe webhook idempotency (prerequisite of E02-S04)

Status: ready for implementation after prerequisites (2026-12-01 technical review).
The product owner answered Q1–Q7 and the retention/test-delegation follow-ups. The second
review replaces the unsound fetch-timestamp guard with revision-fenced reconciliation, narrows
transition idempotency, and corrects signature, replay, recovery and test contracts.
See `.ai/analysis/pre-implement-2026-12-01-payments-foundation.md`. The product owner approved
those review changes and decisions Q8–Q13 in a follow-up grilling (2026-12-01). Design-only. Implementation is
blocked on E01 Phase 2 (both phases here) and E01 Phase 4 (the CLI step); see Dependencies.
Issues: owed by #8 (E01, Q6a) through domain-foundation Q1; consumed by #18 (E02-S04) first, then #20, #21, #22, #24, #26
Source: `.ai/specs/product-brief.md` (R05/D04, R09/D10, R10/D11, R18/D19), `.ai/specs/backlog.md`
Extends: `.ai/specs/2026-11-27-accounts-and-access.md` (its Q6a follow-up; reuses `defineRoute`, `Clock`, `AuditLog` + `AUDIT_RETENTION`, the `user:role` CLI pattern, core errors)
Extends: `.ai/specs/2026-12-01-domain-foundation.md` (its Q1 split; Money and the monetary-snapshot contract stay there)

Review clarification (2026-12-01): [Connect onboarding](2026-12-01-stripe-connect-onboarding.md)
Q12 explicitly supersedes contract 6's payout-free bookability predicate, preserving old stamps
and S03's batch gate. Q2/Q4/Q13 narrow contract 5's “no Stripe write ... enters #18” sentence
for onboarding account/link/delete calls only; money operations and their dispatcher remain #20/#22.

## 📝 TLDR

**Today** there is no payment code. Nothing can receive Stripe events, and no shared mechanism
moves a record (Connect account, booking, payment, payout) between states. E01 Q6a and
domain-foundation Q1 require both primitives before E02-S04 (#18), the first story with Stripe
webhooks.
**Proposed (future behavior):**
- **Lifecycle helper.** Each record type declares its states and named transitions as pure,
  client-safe code. A transition is a guarded compare-and-set inside the caller's transaction, and
  it appends one row to a forever-kept `state_transition` history. An immediate repeat reaching the current target
  makes no change; request idempotency across cycles remains a consumer responsibility.
  Future consumers (#18, #20, #21, #22, #24, #26) use it.
- **Stripe webhook idempotency.** Two signed endpoints (platform and Connect) accept each Stripe
  event id with at most one committed application of database effects. The event's effects commit in the same transaction as its dedupe record.
  Failures return 500 so Stripe retries. Founders list and replay events that stay failed with
  `npm run payments:webhooks`. Only event metadata is stored. Handlers re-fetch the current object
  from Stripe, so duplicate, retried and out-of-order deliveries all converge on the same result.
  A shared revision fence discards a stale fetch; the request retries it in-process up to three
  times within a 10-second budget before answering 500.
  This adds the official `stripe` SDK. Live keys are refused until E03-S02 (#20).

## 📝 Resolved product decisions (product owner, 2026-12-01)

| # | Question | Decision |
|---|---|---|
| Q1 | One spec or two? | **One spec, two phases.** Phase 1 is the lifecycle helper, Phase 2 the webhook endpoint. Each phase ships alone; #18 needs both. |
| Q2 | Lifecycle helper scope | **Generic.** One helper for every status lifecycle: Connect readiness (#18), booking/payment (#20), cancellation (#21), payout (#22), note (#24), dispute (#26). Each future consuming story declares its own states; existing E01/S01–S03 states are not retrofitted. |
| Q3 | Transition history | **A dedicated append-only `state_transition` table, kept forever.** It holds ids, states, transition name, actor, Stripe event id and time, with no PII or free text. |
| Q4 | Failure handling | **Synchronous processing.** Return 2xx only after commit, else 500, so Stripe retries. `npm run payments:webhooks -- list \| replay` handles events that stay failed. No job runner. |
| Q5 | Failure visibility for founders | **CLI plus structured error logs.** Stripe emails account admins about failing endpoints. Founders check `list` in their daily D19 routine. No mailer or `/backend` page. |
| Q6 | Event payload storage | **Metadata only:** id, source, type, livemode, connected account, object id, Stripe creation time, status, attempts, error code, timestamps. Handlers and replay re-fetch the current object from Stripe. |
| Q7 | New dependency | **Approved: the official `stripe` Node SDK** (pinned API version) and three `STRIPE_*` env vars. Test-mode keys only; live keys are a startup error until #20's spec lifts the guard. |
| Q8 | One global revision fence or one per Stripe object? (post-review) | **One global fence for this foundation.** Rare harmless conflicts between unrelated events are accepted at D16 volume. #20 must reassess per-object fencing before live payments, together with its alerting reassessment. |
| Q9 | Recovery after Stripe's 30-day event retention (post-review) | **No direct status SQL.** #18 ships a reviewed refresh/reconcile CLI for Connect accounts (it reuses #18's initial-refresh and backfill path). #20/#22 decide their own in their specs. |
| Q10 | Ordered transition history (post-review) | **Add a per-subject `seq` now.** It is unique per (`lifecycle`, `subjectId`) and assigned under the subject's row lock, so dispute history (#26) is reliably ordered from the first row. |
| Q11 | Replay audit scope (post-review) | **Audit every syntactically valid replay attempt**, including refusals and retrieve failures, with `forever` retention. |
| Q12 | Fence conflicts in-request (post-review) | **A shared bounded retry helper with up to 3 attempts**, used by webhooks and user refreshes. When the attempts run out, a webhook answers 500 and #18 shows the mentor a friendly "Stripe is still updating your account; refresh in a moment" message, never a raw error. |
| Q13 | Where #18's new obligations are recorded (post-review) | **This spec and `backlog.md` only.** Comment on tracker #18 when its spec starts. |

## 📝 Dependencies

- ⛔ **E01 Phase 2** (approved, not implemented): `Clock`/`fixedClock`, `AppError` subclasses,
  `defineRoute`, the request container, the transaction composition used by `AuditLog`, the
  root-env loader and pool closure. Both phases here need it.
- ⛔ **E01 Phase 4** (the `tsx` CLI pattern) for step 9 (CLI). As in domain-foundation, the step
  either waits for it or adds `tsx` itself the way E01 specifies.
- **Domain-foundation is not needed.** No Money or settings are read here. Consumers combine both.
- **Unblocks:** #18 (first consumer of both primitives), then #20/#21/#22/#24/#26 for the lifecycle
  helper and #20/#22 for webhooks.
- Cradle key names (`clock`, `auditLog`, the request-scope API) follow whatever E01 ships.

## 📝 Problem Statement

- **#18 (E02-S04).** "Marked ready for payout" changes when Stripe says so. `account.updated`
  arrives minutes or days after the mentor leaves onboarding, more than once, and in no
  guaranteed order. #18 needs a verified, idempotent Connect webhook and a guarded readiness
  lifecycle. AC2 ("not paid out without onboarding") and AC3 ("unsupported country") read that state.
- **#20 / #21 / #22.**
  - "No paid booking exists" after a failed payment, the 24-hour cancellation rule and "payout
    held, not sent" are all state changes.
  - Users trigger some of them and Stripe events trigger others, so the two can race. A mentee
    can cancel while `checkout.session.completed` is in flight.
- **#24 / #26.** The note approve/decline and dispute decisions are status lifecycles too, and a
  dispute needs the history of what happened to a booking.
- **Stripe's delivery contract.**
  - Events are delivered at least once, with no ordering guarantee.
  - Live mode retries a failing endpoint for up to 3 days; test mode retries fewer times.
  - Every request must be authenticated by its signature, not by a session or an Origin.
- **Without shared primitives,** each story hand-rolls signature checks, dedupe and
  `UPDATE … SET status`. One double-processed `checkout.session.completed`, or a stale event
  overwriting a newer state, confirms a booking twice or releases money. With no history, nobody
  can say who or what moved a booking.

## 📝 Prior spec drift

- E01 Q6a and domain-foundation Q1 promise "lifecycle helper and webhook idempotency" with no
  further contract. This spec defines it. Nothing in either spec is superseded.
- E01's `defineRoute`, `Clock`, `AuditLog` and CLI pattern are **specified but not
  implemented**. Today the code has only `packages/core/src/errors.ts`, the DI helpers, an empty
  entity registry and `/api/health`. This spec designs against the E01 contracts and is gated on
  them (Dependencies).

## 📝 Proposed Solution

**Scope:** the lifecycle definition and transition service, the `state_transition` history, two
Stripe webhook routes, the `stripe_event` dedupe record, the singleton reconciliation fence, the handler registry (empty in this spec),
the Stripe client and config, and the `payments:webhooks` CLI.
**Non-goals:** concrete lifecycles (Connect readiness, booking, payment, payout, note, dispute),
Checkout sessions, Connect account creation, transfers, refunds and any Stripe write call. Also
out: the `/backend` failed-events screen, alerting by email, background jobs, and live mode.

1. **`@devmentor/core/lifecycle`** (pure, framework-agnostic). `defineLifecycle` validates a
   declaration of states, initial state and named transitions (`from[] → to`). `targetOf` and
   `canTransition` answer questions without I/O. UI uses them to show allowed actions; the server
   checks transition legality after caller authorization.
2. **`lifecycleProperties(def)` and the `StateTransition` entity in `@devmentor/db`.** The first is
   a column helper that gives an entity a constrained `status` and `statusChangedAt`. The second
   is the append-only history (triggers forbid UPDATE, DELETE and TRUNCATE).
3. **`LifecycleService` in `app/src/server/lifecycle/`.** `transition()` locks and reads the
   subject inside the caller’s transaction, then checks its current state before updating and
   appending history. Current target → `unchanged`; illegal source → `InvalidTransitionError`.
4. **Stripe webhooks in `app/src/server/stripe/`.**
   - Two `defineRoute` POST routes (`/api/stripe/webhook`, `/api/stripe/connect-webhook`), each
     with its own signing secret.
   - A `WebhookProcessor` verifies the signature, checks endpoint source and livemode,
     short-circuits duplicates, runs the handler's network `load` **outside** the transaction,
     then claims the `stripe_event` row and runs `apply` **inside** one transaction.
   - Normal failure rolls back effects; a separate autocommit statement records `failed`
     without downgrading concurrent success. Lost commit acknowledgement returns 500 for retry.
5. **`npm run payments:webhooks -- list | replay`**, a thin CLI over the processor. `replay`
   re-fetches the event through the Stripe API (trusted by the secret key) and runs the same path,
   with an audit event.

**Research (how market leaders handle it):**
- *Stripe's own guidance:* verify the signature on the raw body with a timestamp tolerance; dedupe
  by event id; return 2xx quickly; do not rely on ordering; fetch the latest object state when
  order matters. We follow all five. The "fetch" rule is what makes metadata-only storage (Q6) safe.
- *Shopify, GitHub and Svix (the Standard Webhooks spec)* use the same at-least-once delivery,
  delivery-id dedupe and HMAC-over-timestamp-and-body. Svix and Hookdeck add a durable inbox and
  async workers. We skip both (Q4): synchronous processing plus Stripe's retries covers
  10–100 events a week without a queue.
- *State machines:* XState-style statecharts and Rails AASM/`statesman` declare transitions
  centrally. `statesman` keeps a separate transitions table rather than relying only on a status
  column, which is the Q3 design. We skip statecharts (no nesting, guards or actions are needed),
  and we skip AASM's in-memory callbacks: the compare-and-set lives in SQL, because two app
  instances can race.
- *Pay (Rails) and dj-stripe* mirror Stripe objects in local tables from webhooks. We do not mirror
  objects. Each consumer stores only the fields its story needs, reached through the lifecycle.

**Alternatives rejected:**
- *Dedupe by a unique insert only, with effects outside the transaction:* a crash between the two
  marks an event done whose effects never landed, or applies effects twice.
- *Process-then-insert with `ON CONFLICT` at the end:* two concurrent deliveries both run the
  effects.
- *Trust `event.data.object`:* an out-of-order `account.updated` would roll readiness back. Storing
  payloads would also put PII at rest (Q6).
- *ORM read, then assign `status`, then flush:* last writer wins between two app instances.
  Version columns (optimistic locking) would force every consumer to retry.
- *A single `WITH … FOR UPDATE` CTE + `UPDATE`:* one round trip, but its correctness depends on
  CTE materialization and EvalPlanQual details. Two plain statements (`SELECT … FOR UPDATE`, then
  `UPDATE`) are obviously correct and cost one extra round trip.
- *Hand-rolled HMAC verification:* rejected by Q7.

## 📝 Architecture

```mermaid
flowchart LR
    classDef new fill:#2f6feb,color:#fff,stroke:#1b4fb0
    classDef e01 fill:#fde68a,color:#111,stroke:#b45309
    classDef later fill:#e5e7eb,color:#111,stroke:#9ca3af,stroke-dasharray:4
    classDef ext fill:#fff,color:#111,stroke:#111
    stripeApi["Stripe (test mode)"]:::ext
    lc["core: lifecycle (pure)"]:::new
    lcdb["db: lifecycleProperties, StateTransition"]:::new
    lcs["app/server: LifecycleService"]:::new
    routes["routes /api/stripe/webhook, /connect-webhook"]:::new
    proc["app/server: WebhookProcessor + handler registry"]:::new
    ev["db: StripeEvent"]:::new
    cli["CLI payments:webhooks"]:::new
    client["app/server: Stripe client + config"]:::new
    guard["E01 defineRoute"]:::e01
    clock["E01 Clock"]:::e01
    audit["E01 AuditLog"]:::e01
    s04["#18 Connect readiness handler + lifecycle"]:::later
    e03["#20-#22 booking/payment/payout"]:::later
    stripeApi -->|signed POST| routes
    routes --> guard
    routes --> proc
    proc --> client
    client -->|re-fetch| stripeApi
    proc --> ev
    proc --> clock
    cli --> proc
    cli --> audit
    lcs --> lc
    lcs --> lcdb
    lcs --> clock
    s04 --> proc
    s04 --> lcs
    e03 --> lcs
    e03 --> proc
```

Consumers plug in **handlers** (one per event type and source) and **lifecycle definitions**.
They never write `stripe_event` or `state_transition` rows, and they never `UPDATE` a status
column directly.

### Package placement

| Package | New code |
|---|---|
| `core` | `lifecycle.ts` → entry point `@devmentor/core/lifecycle` |
| `db` | `lifecycle.ts` (`lifecycleProperties`), exported from `@devmentor/db`; `entities/state-transition.ts`, `entities/stripe-event.ts`, `entities/stripe-reconciliation.ts`, all registered in `entities/index.ts`; migrations `--name state-transition` (Phase 1) and `--name stripe-event` (Phase 2) |
| `app/src/domain/lifecycles/` | empty folder + `README.md` naming the convention (one file per lifecycle; client-safe; covered by domain-foundation's `app/src/domain` lint block, or this spec adds that block if it lands first) |
| `app/src/server/lifecycle/` | `lifecycle-service.ts`, `transition-actor.ts` |
| `app/src/server/stripe/` | `stripe-config.ts` (zod env, parsed once), `stripe-client.ts` (`globalSingleton` SDK instance), `webhook-processor.ts`, `webhook-handlers.ts` (handler type + `WEBHOOK_HANDLERS` registry, empty here), `webhook-errors.ts`, `stripe-reconciliation.ts` (shared revision fence), `stripe-event-format.ts` (CLI lines) |
| `app/src/app/api/stripe/webhook/route.ts`, `…/connect-webhook/route.ts` | `export const POST = defineRoute(...)`; one shared adapter in `webhook-route.ts` |
| `app/src/instrumentation.ts` (E01) | `register()` also validates `stripe-config` |
| `app/src/server/access/audit-log.ts` (E01) | `AuditAction` `stripe_event.replayed`, retention `forever` |
| `app/src/cli/payments-webhooks.ts` | `main(argv, deps): Promise<number>` with `deps = { openProcessor, closeOrm, out, err, osUser }` + bootstrap; scripts `payments:webhooks` in the app and a root delegate |
| `packages/e2e` | `tests/stripe-webhooks.e2e.ts`, `tests/state-transition.e2e.ts`; app-server env gets test Stripe values |

**New dependency (Q7):** `stripe` (official SDK) in `@devmentor/app` `dependencies`, pinned to
one major version. `STRIPE_API_VERSION` is a constant in `stripe-client.ts` equal to that major's
pinned version. An SDK upgrade is a deliberate change, reviewed with Stripe's upgrade notes. No
`serverExternalPackages` change is needed; add it only if the build proves otherwise.

### Lifecycle definitions (`@devmentor/core/lifecycle`)

```ts
type LifecycleDefinition<S extends string, T extends string> = {
  readonly name: string;                         // stored in history; snake_case, e.g. "connect_account"
  readonly states: readonly S[];
  readonly initial: S;
  readonly transitions: Readonly<Record<T, { readonly from: readonly S[]; readonly to: S }>>;
};
defineLifecycle<const S, const T>(def): LifecycleDefinition<S, T>   // validates, then deep-freezes
targetOf(def, transition: T): S
canTransition(def, from: S, transition: T): boolean
isTerminal(def, state: S): boolean                // no transition lists it in `from`
class InvalidTransitionError extends AppError     // code "invalid_transition", 409; fields lifecycle, transition, from
```

- **Definition-time validation** throws `TypeError` (these are programming errors).
  - `name` matches `^[a-z][a-z0-9_]{0,62}$`; states and transition names match `^[a-z][a-z0-9_]{0,39}$`.
  - States are unique and non-empty, and `initial` is one of them.
  - Every `from`/`to` names a declared state; every `from` list is non-empty with unique members.
  - **No self-loop** (`to ∈ from`): it would make an idempotent repeat indistinguishable from a
    real change.
  - Every state is reachable from `initial` in the transition graph; an incoming edge from
    another unreachable state is insufficient. Reject an empty transition map and disconnected cycles.
- **Example (illustrative only; #18 owns the real one):** `connect_account`: `not_started →
  pending (start) → ready (verify) | restricted (restrict)`; `restricted → ready (verify)`;
  `ready → restricted (restrict)`; `not_started → unsupported (reject_country)` for AC3.
- **Stored names are a contract.** `name`, state and transition strings land in the database.
  Renaming one is a data migration, so treat them like column names (BC §3).

### Persistence helpers (`@devmentor/db`)

- `lifecycleProperties(def)` returns `{ status: p.enum(def.states).default(def.initial),
  statusChangedAt: p.datetime().nullable() }`. Spread it into a consumer entity next to
  `baseProperties`. No timestamp freshness column is added. The consumer's migration must contain a `CHECK (status IN (…))`. Review the
  generated SQL and add the check by hand if MikroORM omits it. Changing the state set is a migration.
- `StateTransition` is described in Data Model.

### `LifecycleService` (scoped; `Pick<Cradle, "em" | "clock">`)

```ts
type TransitionActor =
  | { kind: "user"; userId: string }             // the E01 Actor's user id, never client-supplied
  | { kind: "cli"; osUser: string }
  | { kind: "system" }                           // scheduled commands, e.g. a payout sweep
  | { kind: "stripe"; eventId: string };          // webhook handlers and replays

transition<S, T>(def, entity: EntityName, subjectId: string, name: T, by: TransitionActor):
  Promise<{ status: "changed"; from: S; to: S; at: Date } | { status: "unchanged"; to: S }
        >
class LockTimeoutError extends AppError          // code "lock_timeout", 503, retryable
```

1. **Must run inside the caller's transaction.** `em.isInTransaction()` false throws `Error`
   ("transition requires a transaction"). The consumer's own writes and the history row commit or
   roll back together.
2. Flush the unit of work first, so pending changes to the same row are not lost behind a native
   update (lesson 2026-12-01-stamp-in-writer-transaction). Take **one** `now = clock.now()` for
   the operation.
3. `to = targetOf(def, name)`; `from = def.transitions[name].from`.
4. **Lock and read.** Run
   `SELECT status FROM t WHERE id = $1 FOR UPDATE` on the transactional EM's
   connection, with bound parameters. Table and column names come from entity metadata, never
   from input. A racing transition blocks until the other transaction ends, then reads the
   committed row, so exactly one of two racers sees the old status.
   - **Bounded wait.** Before the lock, save `current_setting('lock_timeout')` and call
     `set_config('lock_timeout', '1s', true)`. On success restore the saved value before continuing. On SQL failure the transaction is
     aborted: propagate the original error and require the owner to roll back; do not issue
     restoration SQL in the aborted transaction. `SET LOCAL` is reset by rollback. Never catch
     the error and continue that transaction.
   - SQLSTATE `55P03` maps to `LockTimeoutError`. A webhook then answers 500, and Stripe retries.
5. **Decide**, still holding the lock:
   - No row → `NotFoundError`.
   - `status === to` → `unchanged` with no history row (a duplicate or already-applied
     request). This is state convergence, not a durable request-idempotency receipt.
   - `status ∈ from` → run `UPDATE t SET status = $to, status_changed_at = $now[, updated_at =
     $now] WHERE id = $1`. Then insert a `StateTransition` with
     `from = status` and `seq = 1 + COALESCE(MAX(seq), 0)` for (`lifecycle`, `subjectId`), read in
     the same statement (`INSERT … SELECT`). The subject row lock serializes writers, and the
     unique index rejects any violation of that serialization instead of silently reordering. Refresh a managed instance of the subject if the identity map holds one.
     Return `changed`.
   - Otherwise → `InvalidTransitionError` with the current `from`. The caller decides whether it
     is a 409 to a user, or a handler bug that should fail the event.
6. The actor maps to history columns: `actorKind`, `actorUserId` (user), `actorLabel`
   (`cli:<osUser>` / `system` / `stripe`), `stripeEventId` (stripe).

**Idempotency boundary.** Row locking proves legal state changes and atomic history. It does
not recognize an old request after a state cycle (`pending → ready → restricted`, then an old
`verify`). Consumers must define a durable operation id or expected subject revision for
retriable user/system commands and test a delayed retry across a cycle. This helper does not
promise to authorize a stale command solely because its transition is currently legal.
Stripe observations are revision-fenced by the processor below, not ordered by wall-clock markers.

**Authorization stays with the caller.** The service checks transition legality, not who may
make the move. A mentee's "cancel" goes through `defineAction` + policy first, as E01 requires.

### Consumer contract (binding on #18, #20–#22, #24, #26 specs)

1. **One writer per status.** After creation (initial state from the column default), a lifecycle
   column changes only through `LifecycleService.transition`. Code review rejects direct status
   assignment. Each consumer adds a unit test that its service calls `transition`.
2. **Definitions live in `app/src/domain/lifecycles/<name>.ts`** and are client-safe. The UI
   uses `canTransition` to show actions; the server re-checks through the service.
3. **Webhook handlers are thin.**
   - `load(meta, { stripe })` runs **outside** any transaction. It re-fetches the current
     object (e.g. `accounts.retrieve(meta.objectId)`) and returns a plain value. It never trusts
     a payload, and it never writes.
     - Objects owned by a connected account are fetched with `{ stripeAccount: meta.accountId }`.
       Connect `account.*` objects are the exception: they are fetched by id from the platform.
   - `apply(loaded, ctx)` runs **inside** the processor's transaction, using `ctx.scope` (the
     request scope bound to the transactional EM through E01's transaction composition). It maps
     the fetched state to a transition with `by: { kind: "stripe", eventId }` and
     the same transactional EM for all dependent writes. All Stripe-driven reconciliation
     (including initial reads/backfills in #18) uses the revision fence below.
   - `apply` treats `unchanged` as success. An `InvalidTransitionError` means the
     fetched state has no legal path from ours, which is a handler or lifecycle bug. It rethrows,
     the processor records `failed`, and Stripe retries.
4. **Each consumer spec ships its own race integration test** (lesson 2026-12-01-append-only-and-race-specs:
   a held pg transaction). That includes controlled overlapping Stripe fetches and retry after a revision conflict for Stripe-driven entities. This
   spec's DB-level race guarantee is first exercised by #18.
5. **External writes need recoverable operations.** `changed`/`unchanged` are not receipts for
   a transfer, refund or Checkout call. #20/#22 must persist an operation intent in the business
   transaction, give it an immutable operation id and Stripe idempotency key, and specify how
   retries resume pending work after commit or an ambiguous Stripe response. A retry may need
   to complete that intent even when the subject is already in its target state. Keys identify
   an operation occurrence, not only `subjectId + transition` (cycles must not reuse keys).
   #20/#22 own the mechanism and its crash/retry tests; no Stripe write or dispatcher enters #18
   or this foundation. Domain-foundation’s immutable pre-Checkout monetary snapshot is reused.
6. **Scope boundary.** #18 owns onboarding, capability/country mapping and readiness UI; #22
   owns actual payout suppression/execution. This spec changes no profile approval, price, slot,
   D18 predicate/stamp or batch release gate from S01–S03. Connect is excluded from S03 Q6/Q15’s
   existing predicate; changing it requires a separate explicit decision and preserves old stamps.
7. **#18's owed obligations (Q9, Q12, consumer contract 4).** A `payments:connect -- refresh`
   CLI (reviewed reconcile path for one mentor or all, using `reconcile()` and the lifecycle;
   audited); a backfill for accounts whose `account.updated` events were `ignored` before its
   handler existed; the first real-handler race, failure/retry and fence-conflict integration
   tests; and the mentor-facing copy for an exhausted fence retry.

### Webhook processing (`WebhookProcessor`, scoped)

```ts
type WebhookSource = "platform" | "connect";
type StripeEventMeta = { id: string; source: WebhookSource; type: string; livemode: boolean;
  accountId: string | null; objectId: string | null; createdAt: Date };
interface WebhookHandler<L> {
  readonly source: WebhookSource; readonly type: string;      // unique pair in the registry
  load(meta: StripeEventMeta, deps: { stripe: Stripe }): Promise<L>;
  apply(loaded: L, ctx: { meta: StripeEventMeta; scope: TransactionalScope; now: Date }): Promise<void>;
}
receive(source, rawBody: Uint8Array, signature: string | null): Promise<WebhookOutcome>
replay(eventId: string, by: { osUser: string }): Promise<WebhookOutcome>
// WebhookOutcome = "processed" | "ignored" | "duplicate"; failures throw WebhookError subclasses
```

`TransactionalScope` is an app-owned contract, not a claimed E01 export: it exposes the cradle
whose participating services all use the callback’s transactional EM. Reuse E01’s scope and
rebind that EM for the operation; never open an independent request container/transaction.

Steps for `receive` (`replay` validates its retrieved event at steps 2–3 before entering step 4):

1. **Verify.** Pass the original byte buffer (not parsed/re-serialized JSON) to
   `stripe.webhooks.constructEvent(raw, sig, secretFor(source), 300)`. After SDK verification,
   validate the signed integer `t` against `clock.now()` with `abs(nowSeconds - t) <= 300`;
   the SDK’s age check alone does not reject future-dated signatures. A missing signature,
   invalid/ambiguous timestamp, outside-window timestamp, malformed event envelope, or SDK error gives `InvalidSignatureError` (400 `invalid_signature`).
   Nothing is stored. The warn log carries no body or header.
2. **Mode and source.** Check source first: a non-empty `account` string means Connect;
   absent `account` means platform; malformed fields fail 400. The wrong endpoint always fails
   before the Connect other-mode acknowledgement. Validate `id` against `^evt_[A-Za-z0-9]+$`,
   `type` as a non-empty Stripe event-type string, `livemode` as boolean, `created` as a
   nonnegative safe integer whose seconds map to a valid Date, and `data.object` as an object.
   Malformed envelopes → 400 `invalid_signature`, no row. Limit event/account/object ids to 255 ASCII characters and event types to 100; ids use
   letters/digits/underscores, account ids start `acct_`, and types match `^[a-z][a-z0-9_.]*$`,
   preventing log/CLI control-character injection. A handler requiring
   an object id fails `load` when absent; an unhandled event can record null.
   - **Platform endpoint:** `event.livemode !== config.livemode` → `LivemodeMismatchError` (400
     `livemode_mismatch`).
   - **Connect endpoint:** a mode-mismatched event is acknowledged with 200 `{received:true}`.
     Nothing is stored; an info log records id, type and mode. Stripe sends a live Connect
     endpoint the test-mode events of connected accounts too, so a 400 would make the endpoint
     fail for days once #20 enables live mode.
   - The platform endpoint receiving an event with `account`, or the Connect endpoint receiving
     one without it → `WrongEndpointError` (400 `wrong_endpoint`).
   - These 400s are configuration errors. They are logged at error level, nothing is stored, and
     Stripe keeps retrying, so the failure stays visible (Stripe's failing-endpoint emails, Q5).
3. **Extract metadata.** `objectId` is `event.data.object.id` when it is a string, else null. The
   payload is discarded after this step (Q6).
4. **Duplicate pre-check.** A fresh scalar read of `stripe_event.status`. `processed` or
   `ignored` returns `duplicate` with no Stripe call and no write.
5. **Load.** Find the handler by (`source`, `type`).
   - No handler → outcome `ignored`; skip to step 6 without calling Stripe.
   - Otherwise read the global reconciliation revision below from a fresh scalar query, then
     run `handler.load` outside any transaction. Carry that exact bigint value into step 6. The Stripe client uses `timeout: 3000`
     and `maxNetworkRetries: 0` (the retry helper below owns retries and the time budget). If it throws → record failure (step 8) with code `load_failed`
     or the `AppError` code.
6. **Claim and apply,** in one `em.transactional` (READ COMMITTED), with one `now`:
   - `INSERT INTO stripe_event (…, status = :outcome, attempts = 1, first_received_at =
     last_attempt_at = processed_at = :now, last_error_code = null) ON CONFLICT (id) DO UPDATE
     SET attempts = stripe_event.attempts + 1, last_attempt_at = :now, processed_at = :now,
     status = :outcome, last_error_code = null WHERE stripe_event.status = 'failed' RETURNING id`.
     Every column the CHECKs relate is set in this one statement; PostgreSQL checks CHECKs per
     statement, and they cannot be deferred.
   - **No row returned:** another delivery already committed `processed`/`ignored` → `duplicate`.
     Nothing changes.
   - **Row returned:** this transaction holds the row lock. A concurrent delivery of the same id
     blocks on it, then gets no row once we commit. Run `handler.apply` (skipped for `ignored`),
     then commit. Before `apply`, acquire/advance the revision fence below for handled events.
     If the fence fails or `apply` throws, rollback undoes both claim and revision advance.
7. **Respond.** 200 `{ "received": true }` for `processed`, `ignored` and `duplicate`.
8. **Failure.** If step 5 or 6 throws, roll back. Then, on a **separate autocommit fork** (like
   E01's `ThrottleService`), upsert `status = 'failed'`, `attempts + 1`, `last_error_code`,
   `last_attempt_at` with `WHERE stripe_event.status = 'failed'` on conflict, so a concurrent
   success is never downgraded.
   - Log `{"level":"error","msg":"stripe_webhook_failed",eventId,type,source,code,errorName}`.
     Log no stack text: multiline exception messages can occupy later stack lines too.
     Use fixed error-category names and allowlisted error codes; unknown AppError codes map to
     `internal_error`. Exception names, messages, headers and arbitrary fields are not trusted.
     `errorName` is a fixed internal category, not the exception’s raw name.
   - Respond 500 `{ "error": { "code": "processing_failed" } }`. If recording the failure fails
     too (database down), log both and still answer 500.
   - Failure INSERT supplies all metadata, `attempts = 1`, `processed_at = null`, both receive/attempt
     timestamps and a non-null allowlisted code. Failure UPDATE also sets `processed_at = null`
     in the same statement. A failed attempt increments only after rollback, never twice.
   - A commit acknowledgement can be lost: return 500 without asserting rollback. A fresh fork
     finds either committed success (never downgraded) or failed/no row. Stripe’s retry dedupes
     committed effects. No external Stripe write is allowed in `apply`.

### Revision-fenced Stripe reconciliation (Phase 2 infrastructure)

A fetch-start or fetch-end timestamp cannot order concurrent remote observations. Add a
singleton `stripe_reconciliation` row (`id = 1`, `revision bigint NOT NULL DEFAULT 0`, CHECK
`id = 1 AND revision >= 0`), seeded by the Stripe migration. Use bigint/string-safe driver
conversion, never a JavaScript number. There is no cleanup or revision reset. At this volume,
one global fence across both endpoints/replay deliberately favors correctness over throughput.

1. For a handled event, immediately before `load`, read the committed revision in autocommit
   (fresh scalar read, no identity-map/cache). Missing row is a configuration failure → 500.
2. Inside the **same** transaction as the event claim and all handler effects, before `apply`,
   execute `UPDATE stripe_reconciliation SET revision = revision + 1 WHERE id = 1 AND
   revision = :observed RETURNING revision` with bound bigint input. A concurrent update blocks
   and PostgreSQL re-checks its predicate after the other commit under READ COMMITTED.
3. No returned row → `ReconciliationConflictError` (internal code `reconciliation_conflict`,
   retryable). Roll back the claim and retry through the helper (step 5). Once it is
   exhausted, record failed on the separate fork and answer **500**, so Stripe/replay
   re-fetches on the next delivery. Never acknowledge a discarded snapshot as
   processed. A row returned permits `apply`, even for an unchanged lifecycle state; the revision
   increment commits with effects. Handler failure rolls both back. No handler/duplicate means
   no fence update. Use a scoped 1 s SET LOCAL lock timeout with the same success/rollback
   discipline as LifecycleService. Revision overflow is a logged 500, never wrap/reset.
4. All reconciliation/backfill entry points use this read-before-fetch and transactional
   compare-and-advance protocol. `StripeReconciliationService` is scoped, injected from
   `Pick<Cradle, "em">`; `observe(): Promise<bigint>` is a fresh autocommit read and
   `advance(observed: bigint): Promise<void>` requires the caller’s transaction, flushes pending
   UoW writes, runs the conditional update, restores SET LOCAL on success and throws
   `ReconciliationConflictError extends AppError` (409 `reconciliation_conflict`) on mismatch.
   After the retry helper (step 5) is exhausted, webhook processing maps the conflict to 500; a
   user refresh discards the snapshot and returns a retryable conflict without writes, which the
   consumer shows as friendly copy (Q12). Register `stripeReconciliation` and
   `webhookProcessor` as scoped cradle services; process-wide config/Stripe client are asValue.
   Unit tests cover missing row, transaction preconditions and bigint boundary/overflow mapping.
   Expose the shared service so #18’s initial
   refresh can use it without fabricating a webhook event. It owns no remote writes and composes
   with the caller’s transactional EM; its conflict means discard/refetch or retry, never success.

Thus if A and B both read revision N, only one fetched snapshot commits. The loser retries
against the next revision and re-fetches. This handles A pausing before HTTP, B fetching X,
Stripe moving to Y, A fetching/committing Y, then B trying to apply X. It also handles reversed
response completion. The revision is a conflict fence, not a Stripe object version or an
observation timestamp. If Stripe changes after a completed fetch, the next event reconciles it;
#22 still revalidates payout capabilities at its recoverable operation boundary.

A global fence may cause harmless conflicts between unrelated objects. At 10–100 events/week,
the in-request retry helper, then Stripe retries and the failure CLI, are the accepted recovery
path (Q4/Q5/Q8). #20 reassesses per-object fencing before live payments (Q8). No session lock,
long transaction or network call inside a transaction is introduced.

5. **Bounded retry helper (Q12).** `StripeReconciliationService.reconcile(load, apply, { deadline })`
   runs observe → `load` (outside a transaction) → transaction with `advance` + `apply`. On
   `ReconciliationConflictError` only, it starts again from observe, with **at most 3 attempts**.
   Any other error propagates at once. The webhook processor runs its claim inside the same
   per-attempt transaction, so a conflicted attempt rolls back its claim too. Only the final
   outcome is recorded: a conflict that a later attempt resolves is never written as `failed`.
   Webhooks and #18's user refresh use this helper; nothing else re-implements the loop.

**Time budget.** Stripe documents no fixed webhook response timeout, only that endpoints must
answer quickly. We target a worst case of about **10 s** per request:
- the Stripe client uses `timeout: 3000` and `maxNetworkRetries: 0`;
- every lock wait in an attempt's transaction (event claim, fence, lifecycle row) uses
  `SET LOCAL lock_timeout = '1s'`, with the same success/rollback discipline as
  LifecycleService; real waits at this volume are milliseconds;
- the helper starts a new attempt only while at most 4 s have elapsed since the request began,
  measured with `clock.now()`. Worst case: 4 s (earlier attempts) + 3 s fetch + 3 × 1 s lock
  waits = 10 s. Query time is negligible beside these waits.
A timeout gives the same result as any other failure: rollback, `failed`, 500. If Stripe gives up
before we answer but our transaction commits, its next delivery is a `duplicate` (200). This is
safe because `apply` performs no external writes. Before #20 enables live mode, the hosting
platform's request limit must be confirmed ≥ 15 s; that is recorded as a #20 release gate.

### Routes and configuration

- **Route adapter.** `defineRoute({ access: "public", handler })` with no `input` schema. The
  handler:
  - rejects a `Content-Length` above 512 KiB with 413 `payload_too_large`;
  - reads `request.body` once through a byte-capped reader. It aborts with 413 as soon as 512 KiB
    is exceeded, then passes those exact bytes to the SDK; no `request.text()` or UTF-8
    round trip;
  - checks disabled config first (404 without reading the body or initializing Stripe/ORM);
  - explicitly resolves a request scope (E01 public routes resolve no container by default) and
    calls `receive`;
  - maps errors through `defineRoute`'s `AppError` mapping.
  Responses carry `Cache-Control: no-store`. No session or actor is resolved.
- **Not subject to E01's deferred Origin guard.** That guard targets cookie-authenticated non-GET
  routes. These routes are public, carry no cookies, and authenticate by signature. Stripe sends no
  `Origin`. E01's own text names webhooks as the signature-verified exception. A unit test pins
  that the adapter does not call the Origin check.
- **Env (BC §4)**, parsed once with zod and validated in `register()`:

  | Variable | Format | Meaning |
  |---|---|---|
  | `STRIPE_SECRET_KEY` | `sk_test_…` or `rk_test_…` | API key for re-fetch and replay. A restricted key needs read access to Events plus every resource that handlers re-fetch (Connect accounts from #18 on); each consumer spec lists its additions |
  | `STRIPE_WEBHOOK_SECRET` | `whsec_…` | signing secret of the platform endpoint |
  | `STRIPE_CONNECT_WEBHOOK_SECRET` | `whsec_…` | signing secret of the Connect endpoint |

  - **All three unset:** Stripe is disabled. Both routes return 404, and CLI `replay` exits 1
    with `stripe_not_configured`. `list` reads only the database and still works. `npm run dev`, unit tests and the sandbox keep working without
    Stripe (E01's GitHub-unconfigured pattern).
  - **Some set, some not**, or a malformed value: startup error naming the variables (no values).
  - **A live key (`sk_live_`/`rk_live_`) is a startup error** with "live Stripe keys are refused
    until E03-S02 (#20)" (Q7). `config.livemode` is therefore always `false` in this spec.
    #20's spec removes the guard. Lifting it is a code change and is reviewed.
  - `.env.example` documents all three, plus local testing with `stripe listen --forward-to
    localhost:3000/api/stripe/webhook` and `--forward-connect-to …/connect-webhook`.
- **Stripe Dashboard setup (operator, documented in `.env.example` comments):** create one
  platform endpoint and one Connect endpoint at the two URLs, with API version =
  `STRIPE_API_VERSION`. Subscribe only to event types that have a registered handler; this spec
  registers none, so #18 adds the first subscription. Event fixture schemas/API version are pinned
  to the selected SDK version; signed test envelopes include required id/type/created/livemode/data.

## 📝 Data Model

| Entity (table) | Fields | Constraints / notes |
|---|---|---|
| `StateTransition` (`state_transition`) | `id` uuid PK (`gen_random_uuid()`), `lifecycle` text, `subjectId` uuid, `transition` text, `fromState` text, `toState` text, `actorKind` text (`user \| cli \| system \| stripe`), `actorUserId` uuid?, `actorLabel` text?, `stripeEventId` text?, `occurredAt` timestamptz, `seq` int | No `baseProperties` (append-only, so no `updatedAt`). CHECKs: `seq >= 1`; `fromState <> toState`; `actorKind` in the four values; `actorUserId` not null iff `actorKind = 'user'`; `stripeEventId` not null iff `actorKind = 'stripe'`. Unique index (`lifecycle`, `subjectId`, `seq`) also serves history reads in causal order (Q10). No FKs: subjects live in many tables, and history outlives them. Triggers reject UPDATE, DELETE and TRUNCATE. Kept forever (Q3). |
| `StripeEvent` (`stripe_event`) | `id` text PK (`evt_…`), `source` text (`platform \| connect`), `type` text, `livemode` bool, `accountId` text?, `objectId` text?, `stripeCreatedAt` timestamptz, `status` text (`processed \| ignored \| failed`), `attempts` int ≥ 1, `lastErrorCode` text?, `firstReceivedAt`, `lastAttemptAt`, `processedAt` timestamptz? | CHECKs: status values; `processedAt` not null iff status ≠ `failed`; `lastErrorCode` not null iff status = `failed`; `accountId` not null iff `source = 'connect'`. Partial index on `lastAttemptAt` `WHERE status = 'failed'` for `list`. A status lifecycle of its own, but deliberately **not** built on `LifecycleService` (its failure write happens outside the transaction, and per-event history would duplicate the row). Kept with no cleanup (see Risks). |

| `StripeReconciliation` (`stripe_reconciliation`) | `id` smallint PK = 1, `revision` bigint ≥ 0 | No `baseProperties`; singleton seed in Phase 2 migration. Revision advances only in the effects transaction, never reset/cleaned up. CHECK id = 1 and revision ≥ 0. No PII or relations. |

**Sensitive data.** These tables hold no names, emails, amounts, free text or payloads.
- `actorUserId`, `accountId` (`acct_…`) and `objectId` (`cs_…`, `pi_…`) are pseudonymous ids:
  personal data under GDPR because they link to a person in our DB or at Stripe.
- `lastErrorCode` is a code from our own enum-like set, never an exception message.
- Secrets live only in env. They are never logged, stored or echoed in errors.

```mermaid
flowchart LR
    classDef newEntity fill:#2f6feb,color:#fff,stroke:#1b4fb0
    classDef existingEntity fill:#e5e7eb,color:#111,stroke:#9ca3af
    entity_1["StateTransition"]:::newEntity
    entity_2["StripeEvent"]:::newEntity
    entity_3["User (E01, planned)"]:::existingEntity
    entity_4["any lifecycle entity (consumers)"]:::existingEntity
    entity_1 -.->|"n-1 soft, by stripeEventId"| entity_2
    entity_1 -.->|"n-1 soft, by actorUserId"| entity_3
    entity_1 -.->|"n-1 soft, by (lifecycle, subjectId)"| entity_4
```

All relations are soft (no FKs) on purpose: history must survive subject deletion, and a
transition can reference an event row written in the same transaction.

## 📝 API Contracts

| Entry | Access | Input | Result |
|---|---|---|---|
| `POST /api/stripe/webhook` | public, Stripe signature (platform secret) | raw JSON body ≤ 512 KiB, `Stripe-Signature` header | 200 `{received:true}`; 400 `invalid_signature \| livemode_mismatch \| wrong_endpoint`; 413 `payload_too_large`; 500 `processing_failed`; 404 when Stripe is unconfigured |
| `POST /api/stripe/connect-webhook` | public, Stripe signature (Connect secret) | same | same; other-mode **Connect** event → 200 with no row, after source validation |
| `npm run payments:webhooks -- list [--status failed\|processed\|ignored] [--limit N]` | shell (D19 trust boundary) | defaults: `failed`, 50; limit 1–500 | one line per event, newest `lastAttemptAt` first: `evt_… connect account.updated failed attempts=4 code=load_failed last=2026-12-02T10:00:00.000Z`; `No events.` when empty; exit 0 |
| `npm run payments:webhooks -- replay <evt_id>` | shell | id matching `^evt_[A-Za-z0-9]+$` | only for an existing `failed` row: retrieves the event (with `stripeAccount` = row `accountId` for Connect), verifies returned id/source/mode/account/type/object/creation-time identity against the stored row (mismatch → `replay_metadata_mismatch`, no processing), runs steps 2–8 without a webhook signature, then records audit `stripe_event.replayed` (`actorLabel cli:<osUser>`, data `{ outcome: processed \| ignored \| duplicate \| failed, code? }` (refusals/retrieve failures use `failed` with the allowlisted code)) on a separate autocommit fork once the outcome is known, including unknown/non-failed refusal and retrieve/validation failure for syntactically valid ids, so failed replays are audited too; audit failure → exit 1 `replay_audit_failed`, explicitly report the already committed outcome and do not assert rollback; prints `Replayed evt_…: processed`; exit 0. Unknown id, non-failed row, retrieve failure (incl. older than Stripe's 30-day retention), or processing failure → exit 1 with code; pool closed in `finally` |

Exit codes follow E01: 0 success or idempotent no-op, 1 validation/domain/Stripe/database failure.
Unknown subcommands or flags print usage and exit 1.

## 📝 Delta

### Capability: stripe-webhooks

#### ADDED Requirement: Signed delivery only
The system SHALL accept a Stripe webhook only with a valid signature for that endpoint's secret
and a timestamp within 300 seconds, and SHALL store nothing for a rejected delivery.

##### Scenario: Bad or stale signature
- WHEN a POST to `/api/stripe/webhook` carries a signature made with another secret, no
  signature, or a timestamp 301 seconds old or 301 seconds in the future
- THEN the response is 400 `invalid_signature` and no `stripe_event` row exists for that id

#### ADDED Requirement: At-most-once processing per event id
The system SHALL process each Stripe event id with at most one committed application of its database effects (failed attempts may retry), and SHALL answer every later or
concurrent delivery of a processed or ignored event with 200 without reprocessing it.

##### Scenario: Duplicate and concurrent delivery
- WHEN the same signed event is delivered once, then five times concurrently
- THEN all six responses are 200, one `stripe_event` row exists with `attempts = 1`, and its status is unchanged

##### Scenario: Concurrent first deliveries
- WHEN five deliveries of a never-seen event id arrive concurrently
- THEN all five responses are 200 and exactly one `stripe_event` row exists, with `attempts = 1`

#### ADDED Requirement: Unhandled event types are acknowledged
The system SHALL acknowledge a validly signed event whose type has no handler with 200, and
SHALL record it as `ignored` without calling Stripe.

##### Scenario: Unknown type
- WHEN a signed `customer.created` event reaches the platform endpoint
- THEN the response is 200 and its row has status `ignored` and `processedAt` set

#### ADDED Requirement: Failed processing is retried and visible
The system SHALL answer 500 when processing fails, SHALL roll back the event's effects, SHALL
record the event as `failed` with an error code and attempt count, and SHALL process it normally
on a later successful delivery or replay.

##### Scenario: Handler failure then retry
- WHEN a handler's `apply` throws on the first delivery and succeeds on the second
- THEN the first response is 500 with row `failed`, `attempts = 1`; the second is 200 with row `processed`, `attempts = 2`, and the handler's effects exist exactly once

Verified at unit level here (the production registry is empty). #18's e2e, with the first real
handler, owes the database-level oracle.

#### ADDED Requirement: Mode and endpoint guard
The system SHALL refuse (400) a signed event that arrives at the wrong endpoint for its
`account` field, or a platform event whose livemode differs from the configured key's mode. It
SHALL acknowledge (200) an other-mode Connect event. For every rejected or other-mode delivery it SHALL store nothing. Same-mode valid events
continue to normal processing. Wrong-source rejection precedes mode acknowledgement.

##### Scenario: Live event at the platform endpoint of a test-mode app
- WHEN a validly signed event with `livemode: true` reaches `/api/stripe/webhook`
- THEN the response is 400 `livemode_mismatch` and no row exists

##### Scenario: Other-mode event at the Connect endpoint
- WHEN a validly signed Connect event with `livemode: true` reaches `/api/stripe/connect-webhook`
- THEN the response is 200 and no row exists

##### Scenario: Connect event at the platform endpoint
- WHEN a signed event with an `account` field reaches `/api/stripe/webhook`
- THEN the response is 400 `wrong_endpoint`

#### ADDED Requirement: Operator lists and replays failed events
The system SHALL let the operator list stored events by status and replay a `failed` event
through the same processing path, recording who replayed it.

##### Scenario: List failed events
- WHEN `npm run payments:webhooks -- list` runs with one failed and one ignored event stored
- THEN it prints exactly one line, for the failed event, and exits 0

##### Scenario: Replay refuses a processed event
- WHEN `replay` names an event whose status is `processed`
- THEN it exits 1 with `not_replayable`, its event/effects remain unchanged, and one replay-refusal audit row is written

#### ADDED Requirement: Stripe is optional and test-mode only
The system SHALL disable both webhook routes (404) when no Stripe variable is set, and SHALL
refuse to start with partial Stripe configuration or a live-mode key.

##### Scenario: Live key
- WHEN the app starts with `STRIPE_SECRET_KEY=sk_live_…`
- THEN startup fails with a message naming `STRIPE_SECRET_KEY` and #20, without printing the value

#### ADDED Requirement: Conflicting fetched snapshots must be retried
The system SHALL atomically fence every handled snapshot against the revision observed before
its fetch. A revision conflict SHALL roll back all effects and the event claim and answer 500.

##### Scenario: Delayed older observation
- WHEN A and B observe revision N, B fetches restricted state X, Stripe changes to ready state Y,
  A fetches/applies Y, then B attempts to apply X
- THEN A commits revision N+1, B answers 500 with no effects, and B’s retry re-fetches Y and
  commits without reverting readiness; B is never marked processed for its discarded X snapshot

Step 6 injects controlled load/apply promises in unit tests, covering both response orders and
failure rollback. Step 5 proves the conditional SQL fence using pg. #18 owes the first complete
real-handler/real-database oracle: barriers around load/apply, not sleeps or merely Promise.all;
assert revision, history, subject and stripe_event rows, including retry after B’s 500.

### Capability: state-history

#### ADDED Requirement: Transition history is append-only
The system SHALL keep every recorded state transition permanently and SHALL reject any UPDATE,
DELETE or TRUNCATE of `state_transition` issued through normal (trigger-enforcing) sessions.

##### Scenario: Tampering
- WHEN the application's database role runs `UPDATE`, `DELETE` or `TRUNCATE` on `state_transition`
- THEN the statement fails and the rows are unchanged

The table owner can still bypass the triggers (`ALTER TABLE … DISABLE TRIGGER`,
`session_replication_role`). Only a reviewed migration may do so, for example for erasure (#32).

The lifecycle helper's transition semantics (compare-and-set, `unchanged`, `InvalidTransitionError`)
have no user-observable surface until a consumer exists. They are an internal contract
(Architecture). Each consumer's Delta states its own lifecycle's observable rules.

## 📝 Requirement traceability

| Story criterion | This spec delivers | Still owed by |
|---|---|---|
| #18 AC1 (marked ready after onboarding) | Connect webhook route, dedupe, handler registry, lifecycle CAS + history | #18: `connect_account` lifecycle, `account.updated` handler, Dashboard subscription, race test |
| #18 AC2/AC3 (no payout without onboarding; unsupported country) | lifecycle states readable by #22 | #18 states and copy; #22 payout check |
| #20 AC2/AC3 (confirmed on success; no paid booking on failure/cancel) | platform webhook route; transitions that cannot double-confirm | #20: booking/payment lifecycle, Checkout handlers, live-mode guard removal |
| #21 AC1–AC4 (cancellation rules) | lifecycle guard against racing a payment event | #21 |
| #22 AC3 (payout held without Connect) | lifecycle + history for payouts | #22: payout lifecycle, transfer idempotency keys |
| #24, #26 (note decision, dispute) | generic lifecycle + history | those stories |

This foundation closes no story criterion by itself.

## 📝 Edge Cases & Failure Scenarios

| Case | Behavior |
|---|---|
| Same event delivered twice concurrently | The second claim blocks on the first's row lock. It then gets no row (the first committed) → 200 `duplicate`. If the first rolled back, the second claims and processes. Effects happen exactly once. |
| Out-of-order `account.updated` (older one arrives last) | Revision-fenced `load` re-fetches current state; delivery creation time never authorizes a downgrade. Ready/restricted reverse transitions remain consumer-defined. |
| Overlapping events fetch one object | Both may load, but only one snapshot with a given observed revision commits. The loser re-observes and re-fetches in-request (up to 3 attempts within the time budget), then fails 500 for Stripe's retry; no stale snapshot is ever acknowledged as success. |
| A user transition races a webhook transition on the same record | The row lock serializes them. The loser sees `unchanged` (same target) or `InvalidTransitionError`. A user gets a 409 message from the consumer. For a webhook the error fails the event, and Stripe's retry re-fetches and applies the then-current state. |
| Lock held longer than 1 s | `LockTimeoutError` (503). A webhook gets 500 and is retried; a user action gets a generic retry message. Success restores the prior setting; failure rolls back the transaction and resets SET LOCAL without masking 55P03. |
| Stripe API down during `load` | No transaction is opened, the row is recorded `failed` (`load_failed`) → 500. Stripe retries; replay works once Stripe is back. |
| Database down | Claim fails → 500, and failure recording fails too (both logged). Stripe retries. No rollback claim is made for an uncertain commit acknowledgement; retry observes committed success or retries failed work. |
| Process crash after commit, before the 200 | Stripe retries → `duplicate` → 200. No double effect. |
| Process crash mid-transaction | Rollback leaves no row (or the previous `failed` row). Stripe retries. |
| Event fails beyond Stripe's retry window (live: 3 days; test: a few hours) | The row stays `failed`. Founders see it in `list` (Q5) and run `replay` within Stripe's 30-day event retention. After that, the consumer's reviewed reconcile CLI (Q9; #18 ships `payments:connect -- refresh`) re-fetches the current Stripe object through the same fence and lifecycle; direct status SQL is forbidden. Manual external compensation stays in the R18 note. |
| Endpoint misconfigured (wrong secret, live endpoint pointed at a test app) | Every delivery gets 400; nothing is stored. Stripe emails the account admins about the failing endpoint (Q5). Fix the config; Stripe's retries or a Dashboard resend deliver again. |
| Handler deployed for a type that had earlier `ignored` deliveries | Ignored rows stay ignored; `replay` refuses them (`not_replayable`). The new handler's spec must decide on a backfill (e.g. #18 reads each account's current state). |
| Payload over 512 KiB | 413; Stripe retries and then fails. Stripe events are far smaller; a 413 in logs signals abuse or a misroute. |
| Flood of unsigned requests | Each is rejected after an HMAC check with no DB access. Rate limiting stays with the hosting proxy; no app throttle is added. |
| `transition` called outside a transaction | Programming error thrown in unit tests; never a silent partial write. |
| Transition to a state the record is already in, via another transition name | `unchanged` (the target is reached) with no history row. A consumer that needs to know *which* transition reached it reads the history. |
| Clock skew between instances | `occurredAt` uses the operation's `now` and is informational: clock time cannot prove causal order. Ordered reads use `seq`, which the subject row lock assigns (Q10). |
| E2E without real Stripe | Tests use dummy `sk_test_`/`whsec_` values and send only unhandled types, so no network call happens. Signatures are computed with Node `crypto` (`t=…,v1=HMAC-SHA256(secret, "t.body")`). |

## 📝 Risks & Impact Review

- **New dependency (Q7).** `stripe` joins the fixed stack by this approved spec. The SDK pins an
  API version per major, so an upgrade can change object shapes for handlers. Treat a major bump as
  its own PR that re-runs every handler's tests.
- **Live-mode release gate.** Refusing live keys means nothing here can take real money. #20's
  spec must remove the guard and re-check the 30-day replay and failure-runbook assumptions for
  live mode. It must also reassess per-object fencing (Q8) and confirm that the hosting request
  limit covers the 10 s webhook budget with margin (≥ 15 s). That spec is also where the VAT/labelling answer (domain-foundation Q11) lands.
- **No alerting (Q5, accepted).** A failed event is noticed through `list`, logs or Stripe's
  emails, not a push alert. At 1.0 volume (D16: ~10 sessions/week) a daily check bounds the delay
  to one day. That is enough for Connect readiness, but #20 must reassess it for
  `checkout.session.completed`: a mentee who paid would see "pending" until the event processes.
- **Forever retention.** `state_transition` (Q3) is kept forever. `stripe_event` is kept with no
  cleanup (confirmed by the product owner, see Decisions in play). Both event/history tables hold only pseudonymous ids, and volume is
  tiny. Erasure of `actorUserId` and Stripe ids for a deleted user needs a trigger-bypassing
  migration and belongs to the same erasure follow-up as E01's forever-kept audit data (#32).
- **Hard to reverse.** Stored lifecycle, state and transition names, and `stripe_event` ids, are
  persisted contracts (BC §3). Rollback before any consumer: both migrations' `down()` drop
  their tables. After #18 ships, roll back code only.
- **Transactions span no network calls.** `load` runs before the transaction by design. A handler
  that calls Stripe inside `apply` would hold row locks across HTTP; review rejects it.
- **Repository rules.** Pure lifecycle code goes in `core`, persistence in `db`, routes,
  processing and CLI in `app`. This follows the dependency direction; `core` gains no framework
  import.

## 📝 Decisions in play

| Id | How this spec relies on it | Owner (approval) |
|---|---|---|
| R05/D04 | Stripe is the only provider; Checkout (platform events) and Connect (Connect events) | product owner |
| R09/D10 | No automatic refunds: nothing here issues refunds; manual compensation stays in the R18 note | product owner |
| R18/D19 | Operator = founders; the CLI is the in-product failure tool, and manual fixes after 30 days go to the shared note | product owner |
| D16 | Volume assumption behind synchronous processing and daily checks | product owner |

Q1–Q7 are design decisions approved by the product owner on 2026-12-01. The product owner also
confirmed two follow-up choices after the review (2026-12-01):
- **`stripe_event` has no cleanup job.** It is consistent with Q3/Q6 (ids only), and it avoids a
  second scheduled command.
- **#18 owns the first DB-level race and handler-failure integration tests** (consumer contract 4).

The product owner approved the second review's changes and Q8–Q13 on 2026-12-01 (see Resolved
product decisions). The 10 s time budget is a technical correction made by the author, not a
product decision.

No product-brief decision is superseded.

## 📝 Open Questions

None blocking this foundation. #18 still owes its concrete readiness mapping, onboarding UI and
first real-handler integration proofs. #20’s approval waits for the domain-foundation Q11 tax
answer; its live-mode release gate and recoverable external-operation design are not settled here.

## 📝 Migration & Backward Compatibility

All changes are additive:
- §1: entry point `@devmentor/core/lifecycle`; `lifecycleProperties` from `@devmentor/db`.
- §2: `POST /api/stripe/webhook`, `POST /api/stripe/connect-webhook`.
- §3: tables `state_transition` (Phase 1), `stripe_event` and the seeded `stripe_reconciliation`
  singleton (Phase 2), with phase migrations and the snapshot.
- §4: `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_CONNECT_WEBHOOK_SECRET`, all optional
  as a set.
- §5: `payments:webhooks`.

Existing surfaces are unchanged. Each phase updates `BACKWARD_COMPATIBILITY.md` in the same PR.

## 📋 Phasing

1. **Phase 1 – Lifecycle helper** (after E01 Phase 2): core definitions, db helper and history
   table, `LifecycleService`. No user-visible behavior.
2. **Phase 2 – Stripe webhooks** (after E01 Phase 2; the CLI step also needs E01 Phase 4's
   `tsx`): config, client, `stripe_event`, processor, routes, CLI, e2e.
3. **Phase 3 – Docs and archive.**

Each phase is its own implementation PR and runs lint, typecheck, build and 100% unit coverage.
Phases 1 and 2 also run `test:integration` (schema and routes). Phase 2 does not depend on Phase 1
at runtime, but both must merge before #18.

## 📋 Implementation Plan

### Phase 1 – Lifecycle helper
**Exit:** lifecycle definitions, the history table and `LifecycleService` are exported, fully
unit-tested, and schema-tested end to end. No consumer exists yet.

1. **`packages/core/src/lifecycle.ts` + `lifecycle.test.ts`.** Add `"./lifecycle"` to
   `core/package.json#exports` and BC §1. Tests cover:
   - every definition-time rejection (names, duplicates, unknown states, empty `from`,
     self-loops, unreachable states and disconnected cycles);
   - the deep freeze;
   - `targetOf`/`canTransition`/`isTerminal` on a sample definition;
   - `InvalidTransitionError`'s code, status and fields;
   - type-level: `defineLifecycle` infers literal unions (an `expectTypeOf` test).
2. **`packages/db`.**
   - `lifecycle.ts` (`lifecycleProperties`) + test: the enum items and default come from the
     definition; no timestamp freshness field is generated.
   - `entities/state-transition.ts` + test, registered in `entities/index.ts`.
   - `npm run db:migration:create -- --name state-transition`, then add CHECKs and the three
     append-only triggers by hand (UPDATE/DELETE row triggers + a TRUNCATE statement trigger).
     Commit the snapshot.
   - E2E `tests/state-transition.e2e.ts` (via `pg` on the e2e database): insert a valid row; each
     of UPDATE, DELETE and TRUNCATE fails; each CHECK rejects its violating insert; a duplicate
     (`lifecycle`, `subjectId`, `seq`) is rejected.
3. **`packages/app/src/server/lifecycle/`.**
   - `lifecycle-service.ts` and `transition-actor.ts`; register `lifecycle` as `.scoped()` in
     `Cradle`/`buildContainer()`.
   - Unit tests with a fake EM cover:
     - not-in-transaction throws; flush before the lock; one `now`;
     - changed: history row fields per actor kind, `seq` 1 for the first and max+1 for later
       transitions (bound in the same INSERT … SELECT), managed instance refreshed;
     - `NotFoundError`, `unchanged` and
       `InvalidTransitionError`; delayed cycle repeat documented as requiring consumer guards;
     - `lock_timeout` restored on success; no SQL after a failed statement until rollback; `55P03` →
       `LockTimeoutError`;
     - `updated_at` only when the entity has it; bound parameters only.
   - Add `app/src/domain/lifecycles/README.md`. Add the `app/src/domain` lint block if
     domain-foundation has not landed it.
   - The DB race behavior is owed by #18's integration test (consumer contract 4). Record that in
     the journal.

### Phase 2 – Stripe webhooks
**Exit:** both routes verify, dedupe and ignore against a real database, and the CLI lists events.
Injected unit tests prove handler rollback/claim ordering, failure recording, revision conflicts and
replay. Production registry remains empty; real-handler failure/retry and revision-conflict/refetch
integration proof stays explicitly owed by #18 under the approved delegation. Phase 2 does not
claim that those consumer integration guarantees have already passed.

4. **Dependency and config.**
   - Add `stripe` to `@devmentor/app` dependencies.
   - `stripe-config.ts` + tests: all unset → disabled; partial → error naming variables; malformed
     prefixes; live key → error mentioning #20; no value in any message.
   - `stripe-client.ts` (`globalSingleton`, `STRIPE_API_VERSION`, timeout 3000, `maxNetworkRetries`
     0) + test with `clearGlobalSingleton`.
   - Validate in `register()`. Update `.env.example` and BC §4.
5. **`StripeEvent` and `StripeReconciliation` entities + migration** `--name stripe-event`
   with CHECKs, partial index and the singleton seed; entity tests; snapshot. E2E asserts the
   fresh singleton and exact bigint increment/conditional conflict with two held pg transactions
   in a separately migrated disposable database; assert the second UPDATE is blocked via
   pg_stat_activity before releasing the first, rollback/deadline cleanup in finally;
   no production handler is added. This SQL oracle does not replace #18’s actual processor test.
6. **`webhook-processor.ts`, `webhook-handlers.ts`, `webhook-errors.ts`,
   `stripe-reconciliation.ts` + tests.** The fake EM and
   fake Stripe cover every step 1–8 branch:
   - signature missing/invalid/past/future; exact ±300 s boundaries with fixedClock
     (using the SDK’s `generateTestHeaderString`), malformed/ambiguous t, wrong endpoint secret;
   - source validated before mode; wrong endpoint even with other-mode; malformed envelope;
   - objectId extraction (string/absent);
   - pre-check duplicate (no load call);
   - no handler → ignored (no Stripe call);
   - load throws (allowlisted AppError code vs `internal_error`);
   - claim returns no row → duplicate, `apply` not called;
   - the claim SQL sets `processed_at` and `last_error_code` in the same statement (CHECK-safe);
   - revision read before `load`, bound exact bigint, conditional increment in effects transaction,
     same EM for claim/fence/apply, no fence for duplicate/ignored, conflict → rollback/500/refetch;
   - missing singleton, overflow, SET LOCAL timeout/rollback and ambiguous commit acknowledgement;
   - retry helper (`reconcile`): conflict then success commits once and records no `failed`;
     three conflicts → 500 with one `failed` increment; no new attempt after 4 s elapsed
     (fixedClock); a non-conflict error is not retried; each attempt re-observes and re-loads;
   - Connect other-mode → 200 with no write, platform other-mode → 400;
   - apply throws → rollback, failure upsert on a separate fork, 500;
   - failure-recording throws → still a 500 with both logged;
   - success sets `processedAt`;
   - log/code allowlists reject multiline message/stack/name and arbitrary AppError code leakage.
   Registry test: duplicate (`source`, `type`) pairs throw at module load.
7. **Routes.** `webhook-route.ts` adapter + two `route.ts` files via `defineRoute`. Unit tests:
   - 413 by header and by streamed size;
   - exact signed byte buffer, split UTF-8 chunks, empty/malformed body, one stream read;
   - error mapping;
   - 404 when disabled;
   - `no-store`;
   - no Origin check;
   - correct source per route.
   Update BC §2.
8. **E2E `tests/stripe-webhooks.e2e.ts`.**
   - Setup: `packages/e2e` app-server passes `STRIPE_SECRET_KEY=sk_test_e2e`,
     `STRIPE_WEBHOOK_SECRET=whsec_e2e_platform` and `STRIPE_CONNECT_WEBHOOK_SECRET=whsec_e2e_connect`.
     Signed bodies are built with Node `crypto`.
   - Cover the delivery scenarios below; startup/config and replay failures have step 4/9
     unit oracles. Handler failure and revision-conflict/refetch full-path scenarios remain #18-owned:
     - bad, missing, stale and future signature; valid raw-byte/chunked delivery;
     - ignored `customer.created`, then 5 concurrent duplicates: one row, `attempts = 1`;
     - 5 concurrent **first** deliveries of a new id: one row, `attempts = 1`;
     - `livemode: true` at the platform endpoint (400) and at the Connect endpoint (200, no row);
     - Connect event at the platform endpoint, and a platform event at the Connect endpoint,
       including wrong-source plus other-mode (400, not acknowledgement); malformed envelopes;
     - 413.
   - Assert rows through `pg`.
   - Handler failure → retry is unit-level, because the registry is empty in production. #18's
     e2e covers it with a real handler.
9. **CLI `payments:webhooks`** (needs E01 Phase 4 `tsx`, or adds it per E01).
   - `main` + tests: argument parsing and usage; `list` formatting/empty/limit bounds;
     `replay` refusal for unknown/non-failed rows; Connect `stripeAccount`; retrieve failure;
     retrieved metadata mismatch; processing outcome; an audit row on a separate fork for every
     syntactically valid replay attempt, including refusal/retrieve failure; audit-write failure
     reports exit 1 without undoing or re-running committed effects;
     pool closed in `finally`; `list` works unconfigured; `replay` unconfigured → exit 1.
   - Add `stripe_event.replayed` (`forever`) to `AUDIT_RETENTION`.
   - Scripts in the app and root; BC §5.
   - E2E: run `npm run payments:webhooks -- list --status ignored` against the e2e database and
     assert the line from step 8. Seed one `failed` row with `pg`, then assert that default `list`
     prints only it, and that `replay` of the processed/ignored row exits 1 with
     `not_replayable` (it refuses before any Stripe call).

### Phase 3 – Docs and archive
**Depends on:** Phases 1–2 merged. **Exit:** capability docs and BC updates reflect shipped
primitives, consumer-owned tests remain explicitly tracked, and this spec is archived as implemented.
10. Archive the Delta into `.ai/specs/capabilities/stripe-webhooks.md` and `state-history.md`. Add
    the README pointer from E01's follow-up line through the backlog prerequisites note. Move this
    spec to `.ai/specs/implemented/` when Phases 1–2 have merged.
