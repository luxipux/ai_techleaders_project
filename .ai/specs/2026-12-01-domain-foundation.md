# Domain foundation: Money and versioned operator settings (prerequisite of E02-S03)

Status: draft (2026-12-01): product owner answered Q1–Q6 (all recommended options); fresh-context
review (3 High, 11 Medium, 8 Low) applied; design-only; Phase 2 blocked on E01 (see Dependencies)
Issues: owed by #8 (E01, follow-up Q6a); consumed by #17 (E02-S03) first, then #20, #22, #25
Source: `.ai/specs/product-brief.md` (R08/D09, R10/D11, R21/D28, R18/D19, R01), `.ai/specs/backlog.md`
Extends: `.ai/specs/2026-11-27-accounts-and-access.md` (its Q6a follow-up; reuses `Clock`, `AuditLog` + `AUDIT_RETENTION`, the CLI pattern of `user:role`, core errors)

## 📝 TLDR

**Today** the repository has no money type and nowhere to keep values the operator controls.
Prices would be floats or ad hoc integers, and the R21 bounds and R10 fee would be hard-coded.
**Proposed (future behavior):**
- **`Money`:** a framework-agnostic value type in `@devmentor/core/money`. Amounts are integer
  grosze, the only currency is PLN, and prices are whole złoty. Its fee split always adds back up
  to the price.
- **Versioned operator settings:** an append-only store holding the price bounds (R21: PLN
  90–600 for 25 min, PLN 180–1,200 for 50 min) and the platform fee (R10: 20%). A migration seeds
  the starting values, and founders change them through an audited CLI,
  `npm run operator:settings`.

E02-S03 checks prices against the current bounds. E03 bookings snapshot the fee version in force
at booking time (#22 AC2).

## 📝 Resolved product decisions (product owner, 2026-12-01)

| # | Question | Decision |
|---|---|---|
| Q1 | Split the four Q6a primitives? | **Split.** This spec covers Money and versioned settings, which are all that E02-S03 needs. The lifecycle helper and webhook idempotency move to a `payments-foundation` spec, due before E02-S04 (#18), the first story with Stripe webhooks. |
| Q2 | Price granularity | **Whole PLN**, stored as integer grosze. 20% of a whole-PLN price is always a whole number of grosze. |
| Q3 | What a price means | **The mentor's price is the total the mentee pays.** The fee comes out of it, and the mentor receives price − fee (#22 AC1). VAT/tax treatment is out of scope for 1.0 and is a release risk before the paid launch (#20); see Risks. |
| Q4 | Change surface | **The migration seeds the R21/R10 values; an operator CLI shows and changes them.** It follows E01's `user:role` pattern and writes an audit event. E05-S01 (#25) may add a `/backend` screen on the same service. The command is named `operator:settings` to match `user:role` and `mentor:profile`. |
| Q5 | Bounds narrowed below a saved price | **The saved price stays valid and bookable.** The mentor sees an "outside current bounds" notice and must bring the price inside on their next save. Changing bounds never takes a mentor offline. |
| Q6 | When changes take effect | **Immediately**, for the next price save or booking. There are no scheduled future versions. |

## 📝 Dependencies

- ⛔ **Phase 2 is blocked on E01 Phase 2** (approved, not implemented). It needs `Clock` and
  `fixedClock` (`@devmentor/core/clock`), `ForbiddenError`, `permissions.ts`, the `AuditEvent` entity, `AuditLog`
  with the typed `AuditAction` union and `AUDIT_RETENTION`, the root-env loader and pool closure.
  The `tsx` CLI pattern (`user:role`, `--conditions=react-server`) lands in E01 **Phase 4** step
  10. Step 5 below needs it, so the CLI step waits for E01 Phase 4 or adds `tsx` itself, the way
  E01 specifies. The Cradle key name of the audit log (`auditLog` here) follows whatever E01
  ships.
- **Phase 1 (`Money` and pricing helpers) has no dependency** and can merge before E01.
- **Unblocks E02-S03 (#17).** That spec consumes the contract in "Consumer contract" below.
- **Owed follow-up (Q1):** a `payments-foundation` spec (lifecycle helper and webhook idempotency),
  due before E02-S04 (#18) and E03-S02 (#20). This spec does not provide them.

## 📝 Problem Statement

- **#17 (E02-S03) cannot be built without it:**
  - AC1/AC2 check prices against the operator's bounds and show the allowed range on rejection.
  - R08 makes the bounds operator-set. R21 says the operator changes them, so they cannot be
    constants in code.
- **Later stories need the same primitives:**
  - #20 (E03-S02) shows and charges the price.
  - #22 (E03-S04) splits fee and payout. A changed fee "applies to new bookings and not to earlier
    ones", which requires a versioned fee that a booking can snapshot.
  - #25 (E05-S01) changes bounds and fee.
- **Risk without a shared primitive:** each story would hand-roll floats, rounding and "current
  value" lookups. A float rounding slip, or a fee read at payout time instead of booking time,
  moves real money. Without history, no one could say which fee applied to an old booking.

## 📝 Prior spec drift

- `.ai/specs/2026-11-27-accounts-and-access.md`, header "Follow-up spec (owed, Q6a)". It names four
  primitives for `domain-foundation`. This spec delivers two of them (Q1). The prior spec's text
  stays as the historical record (no supersession: it describes no behavior). The remaining two are
  owed by `payments-foundation`.
- The same spec's `Clock`, `AuditLog` and CLI pattern are **specified but not implemented**. Code
  today has only `packages/core/src/errors.ts` (`AppError`, `NotFoundError`, `ValidationError`) and an
  empty entity registry (`packages/db/src/entities/index.ts`). This spec designs against the E01
  contracts and gates Phase 2 on their implementation (Dependencies).

## 📝 Proposed Solution

1. **`Money` in `core`.** An immutable plain object `{ amountMinor, currency }` with pure
   functions. Integers only, no floats in storage or arithmetic. It is a plain serializable object,
   so Server Components can pass it to Client Components as props.
2. **Pricing rules in `app/src/domain/`** (client-safe, pure): session durations (R01), bounds
   lookup, the in-bounds predicate and `PriceOutOfBoundsError` with the allowed range in its
   message. The E02-S03 form can show the same range the server enforces.
3. **`OperatorSettingsVersion` entity in `db`.** One append-only row per version, holding
   **all** values (a full snapshot, not a diff). The primary key is the integer `version`. A
   migration seeds version 1, and database triggers forbid UPDATE, DELETE and TRUNCATE.
4. **`OperatorSettingsService` in `app/src/server/`** with `current()`, `history()` and
   `change()`. A change requires the expected current version, validates every
   value, and writes the new row and an `operator_settings.changed` audit event in one transaction.
5. **`npm run operator:settings -- show | history | set`**, a thin CLI over the service.

**Research (how market leaders handle it):**
- Stripe, Adyen, dinero.js and Martin Fowler's Money pattern all store integer minor units with
  an explicit currency. We follow this. We skip dinero.js because one currency and four operations
  do not justify a dependency. The `Money` API stays close to it, so swapping later is cheap.
- Stripe Connect fixes `application_fee_amount` **per charge** at creation. The mentor gets the
  remainder. This matches the snapshot-at-booking contract below and rules out reading the
  "current fee" at payout.

**Alternatives rejected:**
- *Floats or `numeric` with JS `number` decimals:* rounding drift, and the fee and payout no longer
  sum to the price.
- *Env vars or code constants for bounds and fee:* every change needs a deploy, and nothing
  records history (#22 AC2 needs it).
- *One mutable settings row plus an audit log:* the audit log has a retention policy and is not
  built for joins, while a booking needs a stable foreign key to the exact values it used.
- *A generic key/value settings table:* loses types and DB checks for four numbers.
- *Scheduled `effectiveFrom`:* rejected by Q6.

## 📝 Architecture

```mermaid
flowchart LR
    classDef new fill:#2f6feb,color:#fff,stroke:#1b4fb0
    classDef e01 fill:#fde68a,color:#111,stroke:#b45309
    classDef later fill:#e5e7eb,color:#111,stroke:#9ca3af,stroke-dasharray:4
    money["core: Money"]:::new
    pricing["app/domain: pricing"]:::new
    svc["app/server: OperatorSettingsService"]:::new
    cli["CLI operator:settings"]:::new
    entity["db: OperatorSettingsVersion"]:::new
    audit["E01 AuditLog"]:::e01
    clock["E01 Clock"]:::e01
    s03["E02-S03 prices/slots"]:::later
    e03["E03-S02/S04 booking, fee split"]:::later
    e05["E05-S01 /backend screen"]:::later
    pricing --> money
    svc --> pricing
    svc --> entity
    svc --> audit
    svc --> clock
    cli --> svc
    s03 --> svc
    s03 --> pricing
    e03 --> svc
    e03 --> money
    e05 --> svc
```

The service is the only writer of settings. Every consumer reads through it, and `pricing`
contains no I/O.

### Package placement

| Package | New code |
|---|---|
| `core` | `money.ts` → entry point `@devmentor/core/money` |
| `db` | `entities/operator-settings-version.ts`, registered in `entities/index.ts`; migration `--name operator-settings` with seed row and append-only trigger |
| `app/src/domain/` (new folder, client-safe pure code; a new `no-restricted-imports` block in `eslint.config.mjs` bans `@/server/*`, `server-only`, `@devmentor/db` and `next/*` there) | `session-duration.ts` (`SESSION_DURATIONS = [25, 50] as const`, `SessionDuration`), `pricing.ts` (`OperatorSettings` type, `priceBoundsFor`, `isPriceWithinBounds`, `assertPriceWithinBounds`, `PriceOutOfBoundsError`) |
| `app/src/server/operator-settings/` | `operator-settings-service.ts`, `settings-rules.ts` (validation), `settings-errors.ts`, `settings-format.ts` (fee and settings text shared by the CLI and later E05), `settings-args.ts` (CLI argument parsing) |
| `app/src/server/access/audit-log.ts` (E01) | new `AuditAction` `operator_settings.changed`, retention `forever` |
| `app/src/cli/operator-settings.ts` | CLI: `export async function main(argv, deps): Promise<number>` with `deps = { openService, closeOrm, out, err, osUser }`, plus a minimal bootstrap that sets `process.exitCode`; `package.json` script `operator:settings` in the app and a root delegate (`-w @devmentor/app`), as E01 does for `user:role` |

No new dependencies, and no change to `next.config.ts`.

### `Money` (`@devmentor/core/money`)

```ts
export type Currency = "PLN";                          // closed union: a new currency needs a product decision (R21)
export interface Money { readonly amountMinor: number; readonly currency: Currency }
export type MoneyRange = { readonly min: Money; readonly max: Money }   // inclusive

money(amountMinor: number, currency?: Currency): Money // safe, non-negative integer, else RangeError
pln(wholeZloty: number): Money                         // pln(90) → { amountMinor: 9000, currency: "PLN" }; non-integer → RangeError
parseWholePln(input: string): Money                    // user input; InvalidAmountError unless /^\d{1,7}$/ after trim
isWholeUnits(m): boolean                               // amountMinor % 100 === 0
add(a, b) / subtract(a, b): Money                      // same currency or TypeError; negative result → RangeError
compare(a, b): -1 | 0 | 1; equals(a, b): boolean
inRange(m, range): boolean                             // min <= m <= max
percentOf(m, basisPoints): Money                       // basisPoints: safe non-negative integer, else RangeError; round half up, integer maths
splitFee(price, feeBasisPoints): { fee: Money; payout: Money }  // fee = percentOf; payout = price − fee
formatMoney(m): string                                 // en-GB, currency code: "PLN 1,200", "PLN 149.50" (U+00A0 after "PLN")
```

- **Errors:** `InvalidAmountError extends AppError` (code `invalid_amount`, 400, message "Enter a
  whole amount in PLN, e.g. 150"). Core's `ValidationError` hard-codes its code, so domain codes
  use `AppError` subclasses. Programming errors stay `RangeError`/`TypeError`.
- **Invariants:**
  - `amountMinor` is a safe, non-negative integer, and every `Money` is frozen.
  - `percentOf` checks `amountMinor * basisPoints` is a safe integer, else `RangeError`. At PLN
    100,000 and 9,999 bp the product is about 1e11, far below 2^53.
  - `splitFee(p).fee + splitFee(p).payout === p` always holds.
- **1.0 scope:** no negative amounts. Refunds and adjustments in E03 are their own records with
  positive amounts and a direction. If a signed amount is ever needed, it is a new type, not a
  relaxed invariant.
- **Rounding rule (fee):** round half up to the grosz, and the mentor gets the remainder. With
  whole-PLN prices (Q2) and whole-percent fees the fee is always exact. The rule only matters for
  fractional-percent fees, such as 17.5% of PLN 149 = 26.075 → PLN 26.08.
- `formatMoney` prints decimals only when the amount has grosze. The UI is English (S02 copy), so
  the locale is fixed and not taken from the request.

### Pricing rules (`app/src/domain/pricing.ts`)

```ts
type OperatorSettings = {
  version: number; effectiveFrom: Date;
  priceBounds: Record<SessionDuration, MoneyRange>;
  feeBasisPoints: number;
};
priceBoundsFor(settings, duration): MoneyRange
isPriceWithinBounds(settings, duration, price): boolean  // range only: min <= price <= max
assertPriceWithinBounds(settings, duration, price): void   // whole PLN first, then range
class PriceOutOfBoundsError extends AppError               // code "price_out_of_bounds", 400; fields duration, range
// message: "The 25-minute price must be between PLN 90 and PLN 600."
```

- **Price shape:** a price that is not whole złoty fails `assertPriceWithinBounds` with
  `PriceNotWholePlnError` (`AppError`, code `price_not_whole_pln`, 400) before the range check. A
  mentor price is whole PLN by Q2, even when it comes from code rather than `parseWholePln`.
  `isPriceWithinBounds` is deliberately range-only, because it drives the Q5 notice for stored
  prices. Stored prices are whole PLN, so the two cannot disagree on real data. A unit test pins
  both on the same non-whole input.
- **Copy:** the error message and E02-S03's "outside current bounds" notice both format amounts
  with `formatMoney`. E02-S03 owns the exact notice text.

### Consumer contract (binding on E02-S03, E03 and E05 specs)

1. **Validate on save, never retroactively (Q5).**
   - Any code path that *writes* a mentor price calls `assertPriceWithinBounds` against
     `current()`, read immediately before validating the write. No lock is needed: under Q5
     either ordering against a concurrent bounds change is acceptable (see Edge Cases).
   - Code that *reads* a stored price for display, listing or booking MUST NOT reject it because
     it is outside the current bounds. It may use `isPriceWithinBounds` to show the mentor an
     "outside current bounds" notice.
   - A save validates every price it writes. E02-S03 decides whether its form always writes both
     prices together, which R21 implies.
2. **Snapshot at booking (#22 AC2).**
   - The booking (E03-S02) stores `priceMinor`, the `feeBasisPoints` in force, and
     `operatorSettingsVersion` (FK to the integer primary key `version`) **at creation**.
   - Fee and payout (E03-S04) are always `splitFee(booking price, booking feeBasisPoints)`. Never
     read `current()` after the booking is created.
3. **Single writer.**
   - Only `OperatorSettingsService.change` creates versions.
   - E05-S01's `/backend` screen calls the same method with a user actor. It does not write rows
     directly or duplicate the value validation. Authorization is the service's job (see
     `change`), not just the page's.
4. **No caching across requests.**
   - `current()` is one indexed single-row query per call. A per-process cache would let one
     instance accept a price under bounds another instance already narrowed.
   - Within one request, callers pass the loaded `OperatorSettings` along instead of re-reading.

### `OperatorSettingsService` (scoped; `Pick<Cradle, "em" | "clock" | "auditLog">`)

- **`current(): Promise<OperatorSettings>`**
  - Returns the row with the highest `version`.
  - No row (the migration did not run) → `SettingsMissingError` (`AppError`, code
    `settings_missing`, 500). Callers fail closed and save no price.
- *No `get(version)` yet:* bookings copy the values they need. E03 adds a lookup with its first
  consumer.
- **`history({ limit = 20 }): Promise<OperatorSettingsVersionView[]>`**
  - Newest first, `limit` capped at 100.
  - Each view adds `changedBy` and `reason` to the settings fields. `changedBy` is
    `changedByLabel` for `system` and `cli:<osUser>`, and `user:<changedByUserId>` for user
    actors.
- **`change(by, { expectedVersion, patch, reason }): Promise<{ status: "changed" | "unchanged"; settings }>`**
  - Runs in one explicit transaction (`em.transactional`):
    0. **Authorize.** A `user` changer must hold the permission `operator.settings`, else
       `ForbiddenError`; this spec adds that permission (operator only) to E01's `permissions.ts`.
       A `cli` changer is trusted: shell access is the operator boundary (D19).
    1. Read the latest row. If its version ≠ `expectedVersion`, throw
       `SettingsChangedError(expectedVersion, currentVersion)`.
    2. Merge `patch` (any of `price25`, `price50`, `feeBasisPoints`) onto the latest values.
    3. Validate with `settings-rules.ts`. Failure throws `SettingsValidationError` (`AppError`, code
       `invalid_settings`, 400) carrying `fieldErrors: Partial<Record<"price25" | "price50" | "feeBasisPoints" | "reason", string[]>>`.
       This is the `ActionResult` shape, so E05-S01's form reuses it. Messages are complete
       sentences that name the duration, e.g. `price25: ["25 min: minimum must not exceed
       maximum"]`. The CLI prints each message on its own line.
    4. If the merged values equal the latest values, return `unchanged`. Nothing is written and no
       audit event is recorded (idempotent like `user:role`).
    5. Insert version `latest + 1` with `effectiveFrom = clock.now()` and the trimmed `reason`.
       From `by`: `changedByLabel` is `user` or `cli:<osUser>` (E01's `actorLabel` vocabulary),
       and `changedByUserId` is set for user changers only.
    6. Record `AuditLog.record({ actor: by, action: "operator_settings.changed", subject: { type: "operator_settings", id: String(newVersion) }, data: { fromVersion, toVersion, changes } })`.
       `changes` is keyed by column (`price25MinMinor`, `price25MaxMinor`, `price50MinMinor`,
       `price50MaxMinor`, `feeBasisPoints`). It lists only changed columns, each as `[old, new]`
       integers, and carries no reason text and no PII.
  - **Race:** two transactions with the same expected version both pass step 1. The
    primary key on `version` rejects the second insert (PostgreSQL 23505, raised once the first
    commits). The service maps that violation to `SettingsChangedError`. There is no retry: the operator must re-read what they
    are changing.
  - `by: SettingsChanger = { kind: "user"; userId: string; permissions: ReadonlySet<Permission> } | { kind: "cli"; osUser: string }`.
    The CLI variant is E01's `RoleService` `by`, and the user variant follows E02-S01's
    `{ kind: "user", userId }` plus the actor's permissions. Anonymous actors are not
    representable.
- **Errors** (`settings-errors.ts`, all `AppError`):
  - `SettingsChangedError`: code `settings_changed`, 409, carrying `expectedVersion` and
    `currentVersion`. Message: "Settings changed since version N; run show and retry".
  - `SettingsValidationError`: code `invalid_settings`, 400, carrying `fieldErrors`.
  - `SettingsMissingError`: code `settings_missing`, 500.
  - E01's `ConflictError` and core's `ValidationError` hard-code their codes, so these are `AppError`
    subclasses.
- **Validation rules** (`settings-rules.ts`), mirrored by DB checks:
  - Each bound is whole PLN, with `PLN 1 ≤ min ≤ max ≤ PLN 100,000`. The PLN 100,000 cap is
    technical (fat-finger guard and integer safety), not a product limit.
  - `feeBasisPoints` is an integer with `0 ≤ fee ≤ 9,999` (below 100%).
  - `reason` is required: 1–500 characters after trimming, with control characters other than
    newline rejected. The CLI prints the guidance "Do not include personal data".
- **Fee display** (`settings-format.ts`): basis points / 100 with up to 2 decimals and no trailing
  zeros. 2000 → "20%", 1750 → "17.5%", 1755 → "17.55%". A change line reads
  "Fee: 20% → 18%", and a bounds line "25 min: PLN 90 – PLN 600 → PLN 100 – PLN 600".
- **Registration:** in `Cradle` as `operatorSettings: OperatorSettingsService`, `.scoped()`.

## 📝 Data Model

| Entity (table) | Fields | Constraints / notes |
|---|---|---|
| `OperatorSettingsVersion` (`operator_settings_version`) | `version` int **PK** (assigned by the service as latest + 1, not a sequence); `effectiveFrom` timestamptz (from `Clock`); `currency` text; `price25MinMinor`, `price25MaxMinor`, `price50MinMinor`, `price50MaxMinor` int; `feeBasisPoints` int; `changedByUserId` uuid?; `changedByLabel` text; `reason` text | **No `baseProperties`:** the table is append-only, so `updatedAt` has no meaning and `effectiveFrom` is the creation instant. There is no uuid `id`: bookings reference the integer `version` directly. Checks: `version >= 1`; `currency = 'PLN'`; each amount `% 100 = 0` and between 100 and 10,000,000; `min <= max` per duration; `fee_basis_points between 0 and 9999`; `char_length(reason) between 1 and 500`; `changed_by_label in ('system','user') or changed_by_label like 'cli:%'`. No FK on `changedByUserId`, like E01's `AuditEvent`: history survives user deletion. |

- **Migration** (`npm run db:migration:create -- --name operator-settings`). Generate it from the
  entity, then add by hand, after review:
  1. **Check constraints** are declared through the entity's `checks` option (MikroORM 7
     metadata supports `checks`), so they are generated into the migration and the snapshot. No
     raw-SQL fallback: a check missing from the snapshot would vanish on regeneration.
  2. **Append-only guard (hand-written):** one trigger function raising
     `operator_settings_version is append-only`, attached as `BEFORE UPDATE OR DELETE … FOR EACH
     ROW` and `BEFORE TRUNCATE … FOR EACH STATEMENT`. A row trigger alone misses TRUNCATE.
  3. **Seed version 1 (hand-written):** `(1, now(), 'PLN', 9000, 60000, 18000, 120000, 2000, null, 'system', 'Initial values: R21/D28 bounds, R10/D11 fee')`.
     `system` is E01's label for non-human actors. The seed writes no audit event: the migration
     is its own record.
  - `down()` drops the trigger, the function and the table.
  - This is a new, unshared migration, so adding SQL by hand is allowed by AGENTS.md. Triggers are
    not part of the MikroORM snapshot, so `db:schema:check` ignores them. The e2e test is what
    proves they exist.
- **Retention:** settings rows are kept forever. Bookings reference them, and the volume is a
  handful of rows a year. The `operator_settings.changed` audit event is also `forever`.
- **Personal data:** three fields can hold it. The operator's OS username in `cli:<osUser>` and
  `changedByUserId` identify a founder. `reason` is operator-written free text: the CLI warns
  against personal data, and the text stays out of the audit `data` and logs. E01 already keeps
  the same identifiers forever for `role.*`. The append-only triggers make erasure a
  migration-level operation (see Risks).

```mermaid
flowchart LR
    classDef newEntity fill:#2f6feb,color:#fff,stroke:#1b4fb0
    classDef existingEntity fill:#e5e7eb,color:#111,stroke:#9ca3af
    entity_1["OperatorSettingsVersion"]:::newEntity
    entity_2["User (E01, specified)"]:::existingEntity
    entity_3["AuditEvent (E01, specified)"]:::existingEntity
    entity_1 -.->|"n-1 (soft, changedByUserId)"| entity_2
    entity_3 -.->|"0..1-1 (soft, subjectId = version; none for the seed)"| entity_1
```

Neither relation is a foreign key. The future `Booking` (E03-S02) will reference the primary key
`operator_settings_version.version`, n-1. That relation is not drawn because no spec defines it
yet.

## 📝 API Contracts

### CLI `npm run operator:settings -- <command>`

Runs like E01's `user:role` (`tsx --conditions=react-server`): it loads root env, uses a forked
EM, closes the pool in `finally` and has no web surface. It calls the service as
`{ kind: "cli", osUser }`, which needs no permission: shell access to the server is the operator
boundary (D19). `settings-args.ts` parses the `<min>-<max>` shape itself (`/^\d{1,7}-\d{1,7}$/`
after trimming, the same digit rule as `parseWholePln`) and reports CLI-specific messages, e.g.
"Enter whole PLN amounts, e.g. 180-1200".

| Command | Arguments | Output / exit |
|---|---|---|
| `show` | — | exit 0. Prints `Version 3 (effective 2026-12-04 10:15 UTC, by cli:oliwia)`, then `25 min: PLN 90 – PLN 600`, `50 min: PLN 180 – PLN 1,200`, `Fee: 20%` and the reason. Exit 1 with `settings_missing` when no row exists. |
| `history` | `--limit <1-100>` (default 20) | exit 0. One block per version, newest first, in the same format. |
| `set` | `--expect-version <n>` (required); at least one of `--price-25 <min>-<max>`, `--price-50 <min>-<max>` (whole PLN, e.g. `90-600`), `--fee <percent>` (`20`, `17.5`, optional trailing `%`, at most 2 decimals → basis points); `--reason "<text>"` (required) | exit 0 `Changed: version 3 → 4`, with before/after lines for the changed fields; exit 0 `No change (version 3 is current)` for identical values; exit 1 with a message for invalid or duplicate arguments, for `SettingsChangedError` ("Settings changed since version N; run show and retry", N = the expected version), for each validation message (one per line), or for a database error |

Unknown commands or flags exit 1 with usage text. Values are never read from env.

### Service and helper API

See Architecture. These are internal contracts per `BACKWARD_COMPATIBILITY.md` (Cradle, entity
registry). `@devmentor/core/money` is a new public package entry point (§1).

## 📝 Delta

### Capability: operator-settings

#### ADDED Requirement: Initial operator settings
The system SHALL start with settings version 1 holding the R21 price bounds (PLN 90–600 for 25
minutes, PLN 180–1,200 for 50 minutes) and the R10 platform fee of 20%.

##### Scenario: Fresh database
- WHEN migrations run on an empty database and a founder runs `npm run operator:settings -- show` before any change
- THEN it prints version 1 with "25 min: PLN 90 – PLN 600", "50 min: PLN 180 – PLN 1,200" and "Fee: 20%", and exits 0

#### ADDED Requirement: Operator changes settings
The system SHALL let an operator change price bounds and the platform fee through the CLI. A
change creates the next version, effective immediately, and records the audit event
`operator_settings.changed`.

##### Scenario: Change the fee
- WHEN the current version is 1 and a founder runs `set --expect-version 1 --fee 18 --reason "Launch promo"`
- THEN it prints "Changed: version 1 → 2" and "Fee: 20% → 18%", `show` prints version 2 with fee 18% and unchanged bounds, and one audit event records fee basis points 2000 → 1800

##### Scenario: Identical values
- WHEN a founder sets values equal to the current version
- THEN it prints "No change (version N is current)", exits 0, and writes no version or audit event

#### ADDED Requirement: Stale changes are refused
The system SHALL refuse a change whose expected version is not the current version, writing nothing.

##### Scenario: Another founder changed settings first
- WHEN the current version is 2 and a founder runs `set --expect-version 1 --fee 15 --reason "x"`
- THEN it exits 1 with "Settings changed since version 1; run show and retry" and version 2 stays current

##### Scenario: Concurrent changes
- WHEN version 3 is being inserted by another transaction that has not committed yet and a founder runs `set --expect-version 2 --fee 15 --reason "x"`
- THEN the command waits, and after the other transaction commits it exits 1 with "Settings changed since version 2; run show and retry", leaving exactly one version 3

#### ADDED Requirement: Invalid settings are refused
The system SHALL refuse bounds that are not whole PLN or have min above max or outside PLN 1–100,000,
a fee outside 0–99.99%, or a missing reason, writing nothing.

##### Scenario: Minimum above maximum
- WHEN a founder runs `set --expect-version 1 --price-25 700-600 --reason "x"`
- THEN it exits 1 with "25 min: minimum must not exceed maximum" and version 1 stays current

##### Scenario: Grosze in a bound
- WHEN a founder passes `--price-50 180.50-1200`
- THEN it exits 1 with "Enter whole PLN amounts, e.g. 180-1200"

#### ADDED Requirement: Settings history is append-only
The system SHALL keep every settings version unchanged and list them newest first.

##### Scenario: History after two changes
- WHEN versions 1–3 exist and a founder runs `history`
- THEN it prints versions 3, 2, 1 with their values, author labels and reasons

##### Scenario: Direct modification
- WHEN any database client runs UPDATE, DELETE or TRUNCATE on `operator_settings_version`
- THEN PostgreSQL rejects it with "operator_settings_version is append-only"

## 📝 Requirement traceability

| Requirement | Delivered here | Finished in |
|---|---|---|
| #17 AC1 (prices PLN 90–600 / 180–1,200 saved) | seeded bounds, `assertPriceWithinBounds`, `formatMoney` | E02-S03 form and page |
| #17 AC2 (outside → rejected with the allowed range) | `PriceOutOfBoundsError` message with the range | E02-S03 maps it to `ActionResult` field errors |
| #22 AC1 (20% kept, rest paid out) | `splitFee`, seeded 2000 bp | E03-S04 |
| #22 AC2 (fee change applies to new bookings only) | versions + snapshot contract | E03-S02 snapshot columns, E03-S04 |
| #25 AC1/AC2 (operator changes bounds and fee) | `change()` + CLI | E05-S01 may add a `/backend` screen |
| #25 AC3 (manual actions in shared note, R18) | CLI changes are in-product and audited, so no note entry is needed | E05-S01 |

## 📝 Edge Cases & Failure Scenarios

| Case | Behavior |
|---|---|
| Bounds narrowed below a mentor's saved price (Q5) | The price stays stored, shown and bookable at its value. E02-S03 shows the mentor an "outside current bounds" notice whose amounts come from `formatMoney` (E02-S03 owns the copy). The next save of that price must be inside. |
| Mentor saves a price while a founder changes bounds | The save reads `current()` in its own transaction. If the change commits first, the new bounds apply. If the save commits first, its price is valid under the old bounds and is then treated per Q5. No lock is needed, because neither outcome is wrong under Q5. |
| Fee changed between booking and payout | The payout uses the booking's snapshot fee (contract 2). The new fee applies only to bookings created after the change (#22 AC2). |
| A signed-in user without `operator.settings` reaches `change()` (a future E05 bug) | `ForbiddenError`; nothing is written. The page guard is not the only check. |
| Settings row missing (migration not applied) | `SettingsMissingError`: price saves fail with a generic error, and the CLI `show` exits 1 with `settings_missing`. No defaults in code mask the missing migration. |
| Database down during `set` | Exit 1 with a database error, pool closed, nothing written (one transaction). |
| Audit write fails | The transaction rolls back, so no version exists without its audit event. |
| Founder sets a fee of 0% | Allowed (promotion). `splitFee` gives fee PLN 0 and payout = price. |
| Very large bound typo (`--price-50 180-12000`) | Allowed: PLN 12,000 ≤ the PLN 100,000 cap. The CLI prints before/after for the founder to read, and a mistake is corrected by a new version. Mentors who saved a price meanwhile keep it (Q5). |
| Clock skew between app instances | `effectiveFrom` is informational. Ordering and "current" use `version`, never time. |
| `reason` with a newline or quote | Stored as is, length-checked, and printed as plain text. The CLI does not interpret it. |
| `parseWholePln("1e3")`, `"0x10"`, `" 90 "`, `"90.00"`, `"-5"`, `"٣٠"` | Only `" 90 "` is accepted (trimmed to 90). The rest fail with `InvalidAmountError`. The pattern is ASCII digits only. |

## 📝 Risks & Impact Review

- **⚠ Tax treatment (Q3, product/legal, before #20 launches paid sessions).**
  - Prices are the total the mentee pays, and the fee is taken from it. Whether the platform fee
    or the mentor's share carries VAT, and how the price must be labelled to consumers (gross),
    is unresolved.
  - This spec stores and displays only the total, so a later VAT breakdown is additive (new
    fields on the booking). The founders should confirm with an accountant before the first real
    payment.
  - Recorded for the E03-S02 spec as a release gate, not a blocker here.
- **Hard to reverse:** the integer-minor-units representation and the `operator_settings_version`
  table become referenced by bookings (FK). Changing the representation later needs a data
  migration. The full-snapshot row keeps future fields additive: a new column with a default
  for history.
- **Currency lock-in:** `Currency = "PLN"` and a DB check. A second currency needs a product decision
  (R21), a type change and per-currency bounds, but no stored amount changes meaning.
- **Q5 accepted risk (product direction, not a defect):** after the bounds narrow, a mentor can stay
  outside them indefinitely if they never edit their price. E05-S01 may add an operator list of
  such mentors if this turns out to matter.
- **Rollback:** Phase 1 is pure code with no schema. Phase 2's migration `down()` drops the table.
  That is safe only before any consumer (E02-S03) stores prices or bookings reference versions.
  After that, roll back code only.
- **Erasure of operator data:** the triggers block UPDATE and DELETE, so pseudonymizing a
  founder's `changedByLabel`/`changedByUserId`/`reason` needs a migration that disables the
  trigger for one statement. This belongs to the same erasure follow-up as E01's forever-kept
  audit data (#32). Operator data only; no mentee or mentor data is stored here.
- **Repository rules:** money stays in `core` (framework-agnostic), the entity in `db`, rules and
  the CLI in `app`. This follows the dependency direction, and nothing new imports across
  packages.

## 📝 Decisions in play

| Id | How this spec relies on it | Owner (approval) |
|---|---|---|
| R08/D09 | The mentor sets both prices within operator bounds: bounds per duration | product owner |
| R21/D28 | PLN only; seeded bounds 90–600 / 180–1,200; the operator changes bounds | product owner |
| R10/D11 | 20% seeded fee, operator-configurable | product owner |
| R01 | `SESSION_DURATIONS = [25, 50]` | product owner |
| R18/D19 | Operator = founders; the CLI is in-product and audited, so no shared-note entry is needed for it | product owner |

The spec supersedes no decision. Q1–Q6 above are design decisions approved by the product owner
on 2026-12-01.

## 📝 Migration & Backward Compatibility

- Additive only:
  - a new entry point `@devmentor/core/money` (BC §1);
  - a new table and migration (§3);
  - new npm scripts `operator:settings` (§5);
  - a new `Cradle` key and entity registration (internal).
- No existing surface changes, and no env vars are added.

## 📋 Phasing

1. **Phase 1 – Money and pricing rules** (no dependency; no user-visible behavior).
2. **Phase 2 – Versioned operator settings** (after E01 Phase 2; the CLI step also needs E01's
   `tsx` runtime from its Phase 4): entity, migration, service, CLI, integration test.
3. **Phase 3 – Docs and archive.**

Each phase ships as its own implementation PR. Phases 1 and 2 may share one PR if E01 Phase 2 has
already merged. Every phase runs lint, typecheck, build and 100% unit coverage; Phase 2 also runs
`test:integration` (database change).

## 📋 Implementation Plan

### Phase 1 – Money and pricing rules
**Depends on:** nothing. **Exit:** `@devmentor/core/money` and `app/src/domain/*` are exported and
fully tested; nothing consumes them yet.

1. `packages/core/src/money.ts` + `money.test.ts`; add `"./money"` to `core/package.json#exports`
   and to `BACKWARD_COMPATIBILITY.md` §1. The tests cover:
   - **constructor guards:** non-integer, negative, unsafe; `pln(1.5)` and `percentOf` with
     fractional or negative basis points throw `RangeError`;
   - **arithmetic:** `pln`, `add`, `subtract` (including the negative result);
   - **comparisons:** `compare`/`equals`/`inRange` at both inclusive edges;
   - **`percentOf` rounding:** exact 20%, a half-up case (17.5% of PLN 149 → 2608), zero fee,
     overflow guard;
   - **`splitFee`:** the sum invariant over a table of prices × fees;
   - **`formatMoney`:** whole amounts, amounts with grosze, and the NBSP character;
   - **`parseWholePln`:** the hostile-input table from Edge Cases.
2. `packages/app/src/domain/session-duration.ts` and `pricing.ts` + tests:
   - bounds lookup per duration;
   - the in-bounds predicate at min, max, min − 1 PLN and max + 1 PLN;
   - `assertPriceWithinBounds` error code, fields and the exact message for both durations;
   - the `price_not_whole_pln` rejection.

   Add the `no-restricted-imports` block for `packages/app/src/domain/**` (bans `@/server/*`,
   `server-only`, `@devmentor/db`, `next/*`). Prove it with a lint check over a temporary
   violating import, recorded in the journal, not committed.
   Test `isPriceWithinBounds` and `assertPriceWithinBounds` on the same non-whole price: range-only
   true vs `price_not_whole_pln`.

### Phase 2 – Versioned operator settings
**Depends on:** Phase 1; E01 Phase 2 merged (`Clock`, `ForbiddenError`, `AuditEvent`/`AuditLog`,
env loader, pool closure, `permissions.ts`). Step 5 also needs `tsx`, from E01 Phase 4 or added
the way E01 specifies. **Exit:** `operator:settings` works against a migrated database, every
Delta scenario passes in integration, and `db:schema:check` is clean.

3. `db`: `entities/operator-settings-version.ts` (`defineEntity` → class → `setClass`), registered
   in `entities/index.ts`.
   - Declare the checks with the entity `checks` option. Generate the migration
     `operator-settings`, then add the triggers and seed by hand. Commit it with `.snapshot-devmentor.json`.
   - Unit tests cover the entity metadata (registry includes it, property types).
   - On a throwaway database, check `migrate` → `migrate:down` → `migrate` and
     `db:schema:check`, and record the result in the journal.
4. `app/src/server/operator-settings/`: `settings-rules.ts`, `settings-errors.ts`,
   `settings-format.ts` and `operator-settings-service.ts`.
   - Add `operator_settings.changed` to `AuditAction` with `forever` in `AUDIT_RETENTION`.
   - Add the permission `operator.settings` (operator) to `permissions.ts`.
   - Register `operatorSettings` (`.scoped()`) in `Cradle` and `buildContainer()`.
   - Unit tests (fake `em`/transactional, `fixedClock`, fake `AuditLog`):
     - `current` with and without a row;
     - `history` default, limit, cap and the `changedBy` rendering for `system`, `cli:` and user;
     - authorization: a user changer without `operator.settings` gets `ForbiddenError` and no
       writes; with it, success with `changedByLabel = user` and `changedByUserId` set;
     - `change` success: row values, `effectiveFrom` from the clock, audit `data.changes` keyed
       by column with only changed columns and no reason;
     - `settings-format`: fee rendering (2000, 1750, 1755, 0) and the change lines;
     - `change` failures: unchanged no-op (no writes), stale `expectedVersion`, unique-violation
       mapping, every validation rule at its edges;
     - audit failure propagates.
5. `app/src/cli/operator-settings.ts` + `settings-args.ts`.
   - Add the `operator:settings` script to the app and a root delegate (`-w @devmentor/app`).
   - Unit tests for argument parsing: each command; missing or duplicate flags; `--fee` forms
     (`20`, `17.5`, `20%`, `17.555` rejected, `100` rejected); `--price-*` forms; usage text.
   - Unit tests for output formatting of `show`/`history`/`set` and exit codes, with a fake
     service.
   - The CLI is tested through `main(argv, deps)`: exit codes, pool closed on success and failure,
     and `osUser` passed as `cli:<osUser>`. One test covers the bootstrap with a mocked `main`
     setting `process.exitCode`.
6. `packages/e2e/tests/operator-settings.e2e.ts`. Spawn the CLI with the ephemeral
   `DATABASE_URL` and assert on stdout, exit codes and rows read with `pg`:
   - seeded version 1 values (via `pg`) and `show` output format;
   - fee change → next version, the exact "Changed" and "Fee: a → b" lines, and one audit row;
   - identical values → no new row;
   - stale `--expect-version`;
   - **deterministic race:** the test opens a `pg` transaction, inserts version N+1 and keeps it
     open. It starts `set --expect-version N`, waits until `pg_stat_activity` shows the CLI blocked
     on a lock, then commits. It asserts exit 1 with the `settings_changed` message and exactly
     one row N+1. This exercises the real 23505 mapping, not the step-1 check;
   - invalid min > max, and grosze in a bound (`--price-50 180.50-1200`);
   - `history` order;
   - direct `UPDATE`, `DELETE` and `TRUNCATE` rejected by the triggers.

   No browser is involved, so there are no page-error assertions.
   The e2e database is shared across suites and versions cannot be deleted. Assertions are
   therefore relative:
   - Check the seeded values by reading version 1 with `pg`, not by assuming it is current.
   - Take the expected version from `show`.
   - Restore the seeded values with a final `set` in `afterAll` (the race test's hand-inserted row
     carries the seeded values, so it needs no restore of its own).

   Later suites (E02-S03) must read the current bounds the same way.

### Phase 3 – Docs and archive
**Depends on:** Phases 1–2. **Exit:** the docs match the tested behavior.

7. Update the docs:
   - **AGENTS.md:**
     - "Money: use `@devmentor/core/money`; never floats or `numeric` with JS decimals; amounts
       are integer minor units";
     - "operator-controlled values go through `OperatorSettingsService` (single writer, no
       cross-request cache); prices are validated on save only; bookings snapshot the fee version";
     - the `app/src/domain/` folder (client-safe pure rules);
     - `operator:settings` in the command table.
   - **`BACKWARD_COMPATIBILITY.md`:** §3 table + trigger, §5 script.
8. **Archive the Delta** into `.ai/specs/capabilities/operator-settings.md`, move this spec to
   `.ai/specs/implemented/`, and set the implementation journal to done.
