# Payments foundation: lifecycle helper and Stripe webhook idempotency (prerequisite of E02-S04)

Status: reviewed draft (2026-12-01): the product owner answered Q1–Q7 (all recommended options).
A fresh-context review found 2 High, 5 Medium and 6 Low issues; all were applied (claim/CHECK
ordering, the `syncedAt` stale-fetch guard, two-statement locking, the scoped `lock_timeout`,
Connect other-mode acks, log redaction, failed-replay audit). Design-only. Implementation is
blocked on E01 Phase 2 (both phases here) and E01 Phase 4 (the CLI step); see Dependencies.
Issues: owed by #8 (E01, Q6a) through domain-foundation Q1; consumed by #18 (E02-S04) first, then #20, #21, #22, #24, #26
Source: `.ai/specs/product-brief.md` (R05/D04, R09/D10, R10/D11, R18/D19), `.ai/specs/backlog.md`
Extends: `.ai/specs/2026-11-27-accounts-and-access.md` (its Q6a follow-up; reuses `defineRoute`, `Clock`, `AuditLog` + `AUDIT_RETENTION`, the `user:role` CLI pattern, core errors)
Extends: `.ai/specs/2026-12-01-domain-foundation.md` (its Q1 split; Money and the monetary-snapshot contract stay there)

## 📝 TLDR

**Today** there is no payment code. Nothing can receive Stripe events, and no shared mechanism
moves a record (Connect account, booking, payment, payout) between states. E01 Q6a and
domain-foundation Q1 require both primitives before E02-S04 (#18), the first story with Stripe
webhooks.
**Proposed (future behavior):**
- **Lifecycle helper.** Each record type declares its states and named transitions as pure,
  client-safe code. A transition is a guarded compare-and-set inside the caller's transaction, and
  it appends one row to a forever-kept `state_transition` history. A duplicate or stale request
  can never overwrite a newer state. Every status lifecycle uses it (#18, #20, #21, #22, #24, #26).
- **Stripe webhook idempotency.** Two signed endpoints (platform and Connect) accept each Stripe
  event id at most once. The event's effects commit in the same transaction as its dedupe record.
  Failures return 500 so Stripe retries. Founders list and replay events that stay failed with
  `npm run payments:webhooks`. Only event metadata is stored. Handlers re-fetch the current object
  from Stripe, so duplicate, retried and out-of-order deliveries all converge on the same result.
  This adds the official `stripe` SDK. Live keys are refused until E03-S02 (#20).

## 📝 Resolved product decisions (product owner, 2026-12-01)

| # | Question | Decision |
|---|---|---|
| Q1 | One spec or two? | **One spec, two phases.** Phase 1 is the lifecycle helper, Phase 2 the webhook endpoint. Each phase ships alone; #18 needs both. |
| Q2 | Lifecycle helper scope | **Generic.** One helper for every status lifecycle: Connect readiness (#18), booking/payment (#20), cancellation (#21), payout (#22), note (#24), dispute (#26). Each story declares its own states. |
| Q3 | Transition history | **A dedicated append-only `state_transition` table, kept forever.** It holds ids, states, transition name, actor, Stripe event id and time, with no PII or free text. |
| Q4 | Failure handling | **Synchronous processing.** Return 2xx only after commit, else 500, so Stripe retries. `npm run payments:webhooks -- list \| replay` handles events that stay failed. No job runner. |
| Q5 | Failure visibility for founders | **CLI plus structured error logs.** Stripe emails account admins about failing endpoints. Founders check `list` in their daily D19 routine. No mailer or `/backend` page. |
| Q6 | Event payload storage | **Metadata only:** id, source, type, livemode, connected account, object id, Stripe creation time, status, attempts, error code, timestamps. Handlers and replay re-fetch the current object from Stripe. |
| Q7 | New dependency | **Approved: the official `stripe` Node SDK** (pinned API version) and three `STRIPE_*` env vars. Test-mode keys only; live keys are a startup error until #20's spec lifts the guard. |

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
Stripe webhook routes, the `stripe_event` dedupe record, the handler registry (empty in this spec),
the Stripe client and config, and the `payments:webhooks` CLI.
**Non-goals:** concrete lifecycles (Connect readiness, booking, payment, payout, note, dispute),
Checkout sessions, Connect account creation, transfers, refunds and any Stripe write call. Also
out: the `/backend` failed-events screen, alerting by email, background jobs, and live mode.

1. **`@devmentor/core/lifecycle`** (pure, framework-agnostic). `defineLifecycle` validates a
   declaration of states, initial state and named transitions (`from[] → to`). `targetOf` and
   `canTransition` answer questions without I/O. UI uses them to show allowed actions; the server
   uses them to authorize transitions.
2. **`lifecycleProperties(def)` and the `StateTransition` entity in `@devmentor/db`.** The first is
   a column helper that gives an entity a constrained `status` and `statusChangedAt`. The second
   is the append-only history (triggers forbid UPDATE, DELETE and TRUNCATE).
3. **`LifecycleService` in `app/src/server/lifecycle/`.** `transition()` runs a conditional
   `UPDATE … WHERE id = ? AND status IN (from…)` inside the caller's transaction. If a row
   changed, it appends history. If none changed, it re-reads: the target state already reached
   means `unchanged` (idempotent); anything else is `InvalidTransitionError`.
4. **Stripe webhooks in `app/src/server/stripe/`.**
   - Two `defineRoute` POST routes (`/api/stripe/webhook`, `/api/stripe/connect-webhook`), each
     with its own signing secret.
   - A `WebhookProcessor` verifies the signature, checks livemode and endpoint source,
     short-circuits duplicates, runs the handler's network `load` **outside** the transaction,
     then claims the `stripe_event` row and runs `apply` **inside** one transaction.
   - On failure the transaction rolls back and a separate autocommit statement records `failed`.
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
| `db` | `lifecycle.ts` (`lifecycleProperties`), exported from `@devmentor/db`; `entities/state-transition.ts`, `entities/stripe-event.ts`, both registered in `entities/index.ts`; migrations `--name state-transition` (Phase 1) and `--name stripe-event` (Phase 2) |
| `app/src/domain/lifecycles/` | empty folder + `README.md` naming the convention (one file per lifecycle; client-safe; covered by domain-foundation's `app/src/domain` lint block, or this spec adds that block if it lands first) |
| `app/src/server/lifecycle/` | `lifecycle-service.ts`, `transition-actor.ts` |
| `app/src/server/stripe/` | `stripe-config.ts` (zod env, parsed once), `stripe-client.ts` (`globalSingleton` SDK instance), `webhook-processor.ts`, `webhook-handlers.ts` (handler type + `WEBHOOK_HANDLERS` registry, empty here), `webhook-errors.ts`, `stripe-event-format.ts` (CLI lines) |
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
  - Every state except `initial` is the target of some transition.
- **Example (illustrative only; #18 owns the real one):** `connect_account`: `not_started →
  pending (start) → ready (verify) | restricted (restrict)`; `restricted → ready (verify)`;
  `ready → restricted (restrict)`; `not_started → unsupported (reject_country)` for AC3.
- **Stored names are a contract.** `name`, state and transition strings land in the database.
  Renaming one is a data migration, so treat them like column names (BC §3).

### Persistence helpers (`@devmentor/db`)

- `lifecycleProperties(def, { sourceSync? })` returns `{ status: p.enum(def.states).default(def.initial),
  statusChangedAt: p.datetime().nullable() }`. With `sourceSync: true` it also returns
  `sourceSyncedAt: p.datetime().nullable()` (Stripe-driven entities). Spread it into a consumer entity next to
  `baseProperties`. The consumer's migration must contain a `CHECK (status IN (…))`. Review the
  generated SQL and add the check by hand if MikroORM omits it. Changing the state set is a migration.
- `StateTransition` is described in Data Model.

### `LifecycleService` (scoped; `Pick<Cradle, "em" | "clock">`)

```ts
type TransitionActor =
  | { kind: "user"; userId: string }             // the E01 Actor's user id, never client-supplied
  | { kind: "cli"; osUser: string }
  | { kind: "system" }                           // scheduled commands, e.g. a payout sweep
  | { kind: "stripe"; eventId: string };          // webhook handlers and replays

transition<S, T>(def, entity: EntityName, subjectId: string, name: T, by: TransitionActor,
  opts?: { syncedAt?: Date }):                  // required for Stripe-driven transitions (contract 3)
  Promise<{ status: "changed"; from: S; to: S; at: Date } | { status: "unchanged"; to: S }
        | { status: "stale" }>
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
   `SELECT status, source_synced_at FROM t WHERE id = $1 FOR UPDATE` on the transactional EM's
   connection, with bound parameters. Table and column names come from entity metadata, never
   from input. A racing transition blocks until the other transaction ends, then reads the
   committed row, so exactly one of two racers sees the old status.
   - **Bounded wait.** Before the lock, save `current_setting('lock_timeout')` and call
     `set_config('lock_timeout', '5s', true)`. Restore the saved value after the statement, in
     `finally`, so the caller's later statements are unaffected.
   - SQLSTATE `55P03` maps to `LockTimeoutError`. A webhook then answers 500, and Stripe retries.
5. **Decide**, still holding the lock:
   - No row → `NotFoundError`.
   - `opts.syncedAt` given and `source_synced_at >= syncedAt` → `stale`. Nothing is written.
   - `status === to` → `unchanged` with no history row (a duplicate or already-applied
     request). With `syncedAt`, the call still advances `source_synced_at`.
   - `status ∈ from` → run `UPDATE t SET status = $to, status_changed_at = $now[, updated_at =
     $now][, source_synced_at = $syncedAt] WHERE id = $1`. Then insert a `StateTransition` with
     `from = status`. Refresh a managed instance of the subject if the identity map holds one.
     Return `changed`.
   - Otherwise → `InvalidTransitionError` with the current `from`. The caller decides whether it
     is a 409 to a user, or a handler bug that should fail the event.
6. The actor maps to history columns: `actorKind`, `actorUserId` (user), `actorLabel`
   (`cli:<osUser>` / `system` / `stripe`), `stripeEventId` (stripe).

**Why `syncedAt`.** Re-fetching makes a single event independent of its payload. It does not
order **two different** events for the same object. Take evt1, which fetches state X; Stripe then
moves to Y; evt2 fetches Y and applies it first. Without a guard, evt1 then applies X, and
`ready ↔ restricted` is legal both ways. That could mark a restricted account payable.
- The processor reads `syncedAt` from **PostgreSQL** (`SELECT clock_timestamp()`) immediately
  before `load`, so every app instance uses one clock.
- The CAS refuses any fetch older than the last applied one.
- Entities driven by Stripe opt in with `lifecycleProperties(def, { sourceSync: true })`.
  Passing `syncedAt` for an entity without the column is a programming error.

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
     `syncedAt: ctx.syncedAt`.
   - `apply` treats `unchanged` and `stale` as success. An `InvalidTransitionError` means the
     fetched state has no legal path from ours, which is a handler or lifecycle bug. It rethrows,
     the processor records `failed`, and Stripe retries.
4. **Each consumer spec ships its own race integration test** (lesson 2026-12-01-append-only-and-race-specs:
   a held pg transaction). That includes a stale-fetch case for Stripe-driven entities. This
   spec's DB-level race guarantee is first exercised by #18.
5. **Money never moves on an `unchanged` result.** Stripe write calls (transfers, refunds) belong
   to #20/#22. They happen only after a `changed` transition has committed, and they carry an
   idempotency key derived from the subject id and transition. #22 owns that.

### Webhook processing (`WebhookProcessor`, scoped)

```ts
type WebhookSource = "platform" | "connect";
type StripeEventMeta = { id: string; source: WebhookSource; type: string; livemode: boolean;
  accountId: string | null; objectId: string | null; createdAt: Date };
interface WebhookHandler<L> {
  readonly source: WebhookSource; readonly type: string;      // unique pair in the registry
  load(meta: StripeEventMeta, deps: { stripe: Stripe }): Promise<L>;
  apply(loaded: L, ctx: { meta: StripeEventMeta; scope: TransactionalScope; now: Date; syncedAt: Date }): Promise<void>;
}
receive(source, rawBody: string, signature: string | null): Promise<WebhookOutcome>
replay(eventId: string, by: { osUser: string }): Promise<WebhookOutcome>
// WebhookOutcome = "processed" | "ignored" | "duplicate"; failures throw WebhookError subclasses
```

Steps for `receive` (`replay` enters at step 4 with metadata from `stripe.events.retrieve`):

1. **Verify.** A missing signature header, or `stripe.webhooks.constructEvent(raw, sig,
   secretFor(source), 300)` throwing, gives `InvalidSignatureError` (400 `invalid_signature`).
   Nothing is stored. The warn log carries no body or header.
2. **Mode and source.**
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
   - Otherwise read `syncedAt = SELECT clock_timestamp()` from PostgreSQL, then run
     `handler.load` outside any transaction. The Stripe client uses `timeout: 8000`
     and `maxNetworkRetries: 1`. If it throws → record failure (step 8) with code `load_failed`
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
     then commit. If `apply` throws, the rollback also undoes the claim.
7. **Respond.** 200 `{ "received": true }` for `processed`, `ignored` and `duplicate`.
8. **Failure.** If step 5 or 6 throws, roll back. Then, on a **separate autocommit fork** (like
   E01's `ThrottleService`), upsert `status = 'failed'`, `attempts + 1`, `last_error_code`,
   `last_attempt_at` with `WHERE stripe_event.status = 'failed'` on conflict, so a concurrent
   success is never downgraded.
   - Log `{"level":"error","msg":"stripe_webhook_failed",eventId,type,source,code,errorName,frames}`.
     `frames` is the stack **without** its first `Name: message` line. Exception messages, from
     our own code or echoed by Stripe, can carry request data, so they are never logged or stored.
   - Respond 500 `{ "error": { "code": "processing_failed" } }`. If recording the failure fails
     too (database down), log both and still answer 500.
   - `last_error_code` is the `AppError` code or `internal_error`, never a raw message (it may
     contain PII).

### Routes and configuration

- **Route adapter.** `defineRoute({ access: "public", handler })` with no `input` schema. The
  handler:
  - rejects a `Content-Length` above 512 KiB with 413 `payload_too_large`;
  - reads `request.body` once through a byte-capped reader. It aborts with 413 as soon as 512 KiB
    is exceeded, then decodes the bytes once as UTF-8. That string is exactly the raw body Stripe
    signed;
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
  registers none, so #18 adds the first subscription.

## 📝 Data Model

| Entity (table) | Fields | Constraints / notes |
|---|---|---|
| `StateTransition` (`state_transition`) | `id` uuid PK (`gen_random_uuid()`), `lifecycle` text, `subjectId` uuid, `transition` text, `fromState` text, `toState` text, `actorKind` text (`user \| cli \| system \| stripe`), `actorUserId` uuid?, `actorLabel` text?, `stripeEventId` text?, `occurredAt` timestamptz | No `baseProperties` (append-only, so no `updatedAt`). CHECKs: `fromState <> toState`; `actorKind` in the four values; `actorUserId` not null iff `actorKind = 'user'`; `stripeEventId` not null iff `actorKind = 'stripe'`. Index (`lifecycle`, `subjectId`, `occurredAt`). No FKs: subjects live in many tables, and history outlives them. Triggers reject UPDATE, DELETE and TRUNCATE. Kept forever (Q3). |
| `StripeEvent` (`stripe_event`) | `id` text PK (`evt_…`), `source` text (`platform \| connect`), `type` text, `livemode` bool, `accountId` text?, `objectId` text?, `stripeCreatedAt` timestamptz, `status` text (`processed \| ignored \| failed`), `attempts` int ≥ 1, `lastErrorCode` text?, `firstReceivedAt`, `lastAttemptAt`, `processedAt` timestamptz? | CHECKs: status values; `processedAt` not null iff status ≠ `failed`; `lastErrorCode` not null iff status = `failed`; `accountId` not null iff `source = 'connect'`. Partial index on `lastAttemptAt` `WHERE status = 'failed'` for `list`. A status lifecycle of its own, but deliberately **not** built on `LifecycleService` (its failure write happens outside the transaction, and per-event history would duplicate the row). Kept with no cleanup (see Risks). |

**Sensitive data.** Neither table holds names, emails, amounts, free text or payloads.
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
| `POST /api/stripe/connect-webhook` | public, Stripe signature (Connect secret) | same | same |
| `npm run payments:webhooks -- list [--status failed\|processed\|ignored] [--limit N]` | shell (D19 trust boundary) | defaults: `failed`, 50; limit 1–500 | one line per event, newest `lastAttemptAt` first: `evt_… connect account.updated failed attempts=4 code=load_failed last=2026-12-02T10:00:00.000Z`; `No events.` when empty; exit 0 |
| `npm run payments:webhooks -- replay <evt_id>` | shell | id matching `^evt_[A-Za-z0-9]+$` | only for an existing `failed` row: retrieves the event (with `stripeAccount` = row `accountId` for Connect), runs steps 4–8, then records audit `stripe_event.replayed` (`actorLabel cli:<osUser>`, data `{ outcome: processed \| ignored \| duplicate \| failed, code? }`) on a separate autocommit fork once the outcome is known, so failed replays are audited too; prints `Replayed evt_…: processed`; exit 0. Unknown id, non-failed row, retrieve failure (incl. older than Stripe's 30-day retention), or processing failure → exit 1 with code; pool closed in `finally` |

Exit codes follow E01: 0 success or idempotent no-op, 1 validation/domain/Stripe/database failure.
Unknown subcommands or flags print usage and exit 1.

## 📝 Delta

### Capability: stripe-webhooks

#### ADDED Requirement: Signed delivery only
The system SHALL accept a Stripe webhook only with a valid signature for that endpoint's secret
and a timestamp within 300 seconds, and SHALL store nothing for a rejected delivery.

##### Scenario: Bad or stale signature
- WHEN a POST to `/api/stripe/webhook` carries a signature made with another secret, no
  signature, or a timestamp 301 seconds old
- THEN the response is 400 `invalid_signature` and no `stripe_event` row exists for that id

#### ADDED Requirement: At-most-once processing per event id
The system SHALL process each Stripe event id at most once, and SHALL answer every later or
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
SHALL acknowledge (200) an other-mode Connect event. In every case it SHALL store nothing.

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
- THEN it exits 1 with `not_replayable` and nothing changes

#### ADDED Requirement: Stripe is optional and test-mode only
The system SHALL disable both webhook routes (404) when no Stripe variable is set, and SHALL
refuse to start with partial Stripe configuration or a live-mode key.

##### Scenario: Live key
- WHEN the app starts with `STRIPE_SECRET_KEY=sk_live_…`
- THEN startup fails with a message naming `STRIPE_SECRET_KEY` and #20, without printing the value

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
| Out-of-order `account.updated` (older one arrives last) | `load` re-fetches the **current** account. A later delivery fetches state at least as new, giving `unchanged` or a forward transition. |
| Two events for one object processed concurrently, older fetch applied last | The `syncedAt` guard (PostgreSQL clock, read before `load`) returns `stale` for the older fetch. Nothing is written, and the event counts as processed. The record keeps the newest fetched state, even when the reverse transition (`ready ↔ restricted`) is legal. |
| A user transition races a webhook transition on the same record | The row lock serializes them. The loser sees `unchanged` (same target) or `InvalidTransitionError`. A user gets a 409 message from the consumer. For a webhook the error fails the event, and Stripe's retry re-fetches and applies the then-current state. |
| Lock held longer than 5 s | `LockTimeoutError` (503). A webhook gets 500 and is retried; a user action gets a generic retry message. The caller's `lock_timeout` is restored either way. |
| Stripe API down during `load` | No transaction is opened, the row is recorded `failed` (`load_failed`) → 500. Stripe retries; replay works once Stripe is back. |
| Database down | Claim fails → 500, and failure recording fails too (both logged). Stripe retries. No partial effects. |
| Process crash after commit, before the 200 | Stripe retries → `duplicate` → 200. No double effect. |
| Process crash mid-transaction | Rollback leaves no row (or the previous `failed` row). Stripe retries. |
| Event fails beyond Stripe's retry window (live: 3 days; test: a few hours) | The row stays `failed`. Founders see it in `list` (Q5) and run `replay` within Stripe's 30-day event retention. After that, they fix state by hand and record it in the R18 note. |
| Endpoint misconfigured (wrong secret, live endpoint pointed at a test app) | Every delivery gets 400; nothing is stored. Stripe emails the account admins about the failing endpoint (Q5). Fix the config; Stripe's retries or a Dashboard resend deliver again. |
| Handler deployed for a type that had earlier `ignored` deliveries | Ignored rows stay ignored; `replay` refuses them (`not_replayable`). The new handler's spec must decide on a backfill (e.g. #18 reads each account's current state). |
| Payload over 512 KiB | 413; Stripe retries and then fails. Stripe events are far smaller; a 413 in logs signals abuse or a misroute. |
| Flood of unsigned requests | Each is rejected after an HMAC check with no DB access. Rate limiting stays with the hosting proxy; no app throttle is added. |
| `transition` called outside a transaction | Programming error thrown in unit tests; never a silent partial write. |
| Transition to a state the record is already in, via another transition name | `unchanged` (the target is reached) with no history row. A consumer that needs to know *which* transition reached it reads the history. |
| Clock skew between instances | `occurredAt` uses the operation's `now`. Ordering inside one subject is also guaranteed by the row lock, and history is read by `occurredAt` and then `id`. |
| E2E without real Stripe | Tests use dummy `sk_test_`/`whsec_` values and send only unhandled types, so no network call happens. Signatures are computed with Node `crypto` (`t=…,v1=HMAC-SHA256(secret, "t.body")`). |

## 📝 Risks & Impact Review

- **New dependency (Q7).** `stripe` joins the fixed stack by this approved spec. The SDK pins an
  API version per major, so an upgrade can change object shapes for handlers. Treat a major bump as
  its own PR that re-runs every handler's tests.
- **Live-mode release gate.** Refusing live keys means nothing here can take real money. #20's
  spec must remove the guard and re-check the 30-day replay and failure-runbook assumptions for
  live mode. That spec is also where the VAT/labelling answer (domain-foundation Q11) lands.
- **No alerting (Q5, accepted).** A failed event is noticed through `list`, logs or Stripe's
  emails, not a push alert. At 1.0 volume (D16: ~10 sessions/week) a daily check bounds the delay
  to one day. That is enough for Connect readiness, but #20 must reassess it for
  `checkout.session.completed`: a mentee who paid would see "pending" until the event processes.
- **Forever retention.** `state_transition` (Q3) is kept forever. `stripe_event` is kept with no
  cleanup (confirmed by the product owner, see Decisions in play). Both hold only pseudonymous ids, and volume is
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

No product-brief decision is superseded.

## 📝 Migration & Backward Compatibility

All changes are additive:
- §1: entry point `@devmentor/core/lifecycle`; `lifecycleProperties` from `@devmentor/db`.
- §2: `POST /api/stripe/webhook`, `POST /api/stripe/connect-webhook`.
- §3: tables `state_transition` and `stripe_event`, each with its own migration and the snapshot.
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
     self-loops, unreachable states);
   - the deep freeze;
   - `targetOf`/`canTransition`/`isTerminal` on a sample definition;
   - `InvalidTransitionError`'s code, status and fields;
   - type-level: `defineLifecycle` infers literal unions (an `expectTypeOf` test).
2. **`packages/db`.**
   - `lifecycle.ts` (`lifecycleProperties`) + test: the enum items and default come from the
     definition, and `sourceSyncedAt` appears only with `sourceSync: true`.
   - `entities/state-transition.ts` + test, registered in `entities/index.ts`.
   - `npm run db:migration:create -- --name state-transition`, then add CHECKs and the three
     append-only triggers by hand (UPDATE/DELETE row triggers + a TRUNCATE statement trigger).
     Commit the snapshot.
   - E2E `tests/state-transition.e2e.ts` (via `pg` on the e2e database): insert a valid row; each
     of UPDATE, DELETE and TRUNCATE fails; each CHECK rejects its violating insert.
3. **`packages/app/src/server/lifecycle/`.**
   - `lifecycle-service.ts` and `transition-actor.ts`; register `lifecycle` as `.scoped()` in
     `Cradle`/`buildContainer()`.
   - Unit tests with a fake EM cover:
     - not-in-transaction throws; flush before the lock; one `now`;
     - changed: history row fields per actor kind, managed instance refreshed;
     - `NotFoundError`, `unchanged` (with and without `syncedAt` advance) and
       `InvalidTransitionError`;
     - `stale` at equal and older `syncedAt`; `syncedAt` on an entity without the column throws;
     - `lock_timeout` saved and restored, also when the statement throws; `55P03` →
       `LockTimeoutError`;
     - `updated_at` only when the entity has it; bound parameters only.
   - Add `app/src/domain/lifecycles/README.md`. Add the `app/src/domain` lint block if
     domain-foundation has not landed it.
   - The DB race behavior is owed by #18's integration test (consumer contract 4). Record that in
     the journal.

### Phase 2 – Stripe webhooks
**Exit:** both routes verify, dedupe, ignore, fail and retry correctly against a real database,
and the CLI lists events.

4. **Dependency and config.**
   - Add `stripe` to `@devmentor/app` dependencies.
   - `stripe-config.ts` + tests: all unset → disabled; partial → error naming variables; malformed
     prefixes; live key → error mentioning #20; no value in any message.
   - `stripe-client.ts` (`globalSingleton`, `STRIPE_API_VERSION`, timeout 8000, `maxNetworkRetries`
     1) + test with `clearGlobalSingleton`.
   - Validate in `register()`. Update `.env.example` and BC §4.
5. **`StripeEvent` entity + migration** `--name stripe-event` with CHECKs and the partial index;
   entity test; snapshot.
6. **`webhook-processor.ts`, `webhook-handlers.ts`, `webhook-errors.ts` + tests.** The fake EM and
   fake Stripe cover every step 1–8 branch:
   - signature missing/invalid/stale (using the SDK's `generateTestHeaderString`);
   - livemode and wrong-endpoint;
   - objectId extraction (string/absent);
   - pre-check duplicate (no load call);
   - no handler → ignored (no Stripe call);
   - load throws (AppError code vs `internal_error`);
   - claim returns no row → duplicate, `apply` not called;
   - the claim SQL sets `processed_at` and `last_error_code` in the same statement (CHECK-safe);
   - `syncedAt` is read before `load` and passed to `apply`;
   - Connect other-mode → 200 with no write, platform other-mode → 400;
   - apply throws → rollback, failure upsert on a separate fork, 500;
   - failure-recording throws → still a 500 with both logged;
   - success sets `processedAt`;
   - the log line contains no payload and no exception message.
   Registry test: duplicate (`source`, `type`) pairs throw at module load.
7. **Routes.** `webhook-route.ts` adapter + two `route.ts` files via `defineRoute`. Unit tests:
   - 413 by header and by streamed size;
   - a single `text()` read;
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
   - Cover every `stripe-webhooks` Delta scenario except handler failure:
     - bad, missing and stale signature;
     - ignored `customer.created`, then 5 concurrent duplicates: one row, `attempts = 1`;
     - 5 concurrent **first** deliveries of a new id: one row, `attempts = 1`;
     - `livemode: true` at the platform endpoint (400) and at the Connect endpoint (200, no row);
     - Connect event at the platform endpoint, and a platform event at the Connect endpoint;
     - 413.
   - Assert rows through `pg`.
   - Handler failure → retry is unit-level, because the registry is empty in production. #18's
     e2e covers it with a real handler.
9. **CLI `payments:webhooks`** (needs E01 Phase 4 `tsx`, or adds it per E01).
   - `main` + tests: argument parsing and usage; `list` formatting/empty/limit bounds;
     `replay` refusal for unknown/non-failed rows; Connect `stripeAccount`; retrieve failure;
     processing outcome; an audit row on a separate fork for every outcome, including failure;
     pool closed in `finally`; `list` works unconfigured; `replay` unconfigured → exit 1.
   - Add `stripe_event.replayed` (`forever`) to `AUDIT_RETENTION`.
   - Scripts in the app and root; BC §5.
   - E2E: run `npm run payments:webhooks -- list --status ignored` against the e2e database and
     assert the line from step 8. Seed one `failed` row with `pg`, then assert that default `list`
     prints only it, and that `replay` of the processed/ignored row exits 1 with
     `not_replayable` (it refuses before any Stripe call).

### Phase 3 – Docs and archive
10. Archive the Delta into `.ai/specs/capabilities/stripe-webhooks.md` and `state-history.md`. Add
    the README pointer from E01's follow-up line through the backlog prerequisites note. Move this
    spec to `.ai/specs/implemented/` when Phases 1–2 have merged.
