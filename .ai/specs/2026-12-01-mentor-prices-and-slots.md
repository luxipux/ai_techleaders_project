# Mentor prices and 25/50-minute slots (E02-S03)
> ⚠️ Superseded by `.ai/specs/2026-12-01-stripe-connect-onboarding.md` (2026-12-01) — sections: Q6 bookable predicate (adds payout not blocked); Delta requirements "Prices and slots follow the profile's visibility" and "The first bookable moment is recorded once"; MentorBookability isBookable/recordIfBookable hooks. Current state: see the new spec.

Status: reviewed draft (2026-12-01): product owner answered Q1–Q10; cross-spec review corrections applied (see `.ai/analysis/2026-12-01-mentor-prices-and-slots-review.md`) and their product consequences approved as Q11–Q15; design-only; implementation blocked on E01 Phase 4, S01, S02 and both domain-foundation phases (see Dependencies)
Issues: #17 (E02-S03), epic #9 (E02)
Source: `.ai/specs/product-brief.md` (R01, R03, R08/D09, R13/D21, R14/D22, R17/D18 + D31, R21/D28), `.ai/specs/backlog.md`
Extends: `.ai/specs/2026-12-01-domain-foundation.md` (Consumer contract 1, `Money`, pricing rules)
Extends: `.ai/specs/2026-12-01-mentor-profile.md` (`isPublic`, approval lock order, its #17 handoff)
Extends: `.ai/specs/2026-12-01-mentor-invitations.md` (batch readout, its Q4a "published arrives with E02-S03")
Extends: `.ai/specs/2026-11-27-accounts-and-access.md` (guards, `Clock`, `ActionResult`, form primitives, `auth:cleanup`)

## 📝 TLDR

After E01, S01 and S02 are implemented, a mentor with an approved public profile still cannot be
booked. Their page says "Not taking bookings yet", and the founders cannot read D18 (fewer than 5
of a batch's first 20 publishing a bookable session within two weeks pauses invitations), because
"published" does not exist yet. **Proposed (future behavior):**
- On `/mentor/offer` a mentor sets a 25-minute and a 50-minute price inside the operator's
  current bounds, and publishes one-off slots. Each slot is fixed at 25 or 50 minutes and entered
  in Warsaw time. The horizon is today + 56 Warsaw calendar dates, inclusive, rather than
  an elapsed 56 × 24-hour interval.
- The public page `/mentors/<id>` shows the prices and every slot that starts at least two hours
  from now.
- The first supported write observing a mentor **bookable** (public profile, both prices, one
  offerable slot) stamps that instant once on their invitation. `/backend/invitations` turns that stamp into a D18 outcome
  for each invitation and an advisory verdict for each batch, folding in S02's Q12 misses without
  counting anyone twice.

Booking, payment and the price snapshot stay in E03-S02 (#20). Connect stays in E02-S04 (#18).
Here "bookable" is the D18 offer-readiness predicate approved in Q6, not a claim that Checkout
exists. Because of that gap, the founders send batch 1 only once E03-S02 (#20) is live too (Q15).
#17 AC4 is split: this story proves publication/filter timing; #20 proves refusal at
booking time. Record that handoff rather than claiming all of #17 is closed prematurely.
Do not add Stripe fields, Checkout, reservations, payment states or booked-slot protections in
this implementation; #20 owns those protections before enabling booking.

## 📝 Resolved product decisions (product owner, 2026-12-01)

| # | Question | Decision |
|---|---|---|
| Q1 | One spec or two (prices, slots)? | **One spec**, one implementation PR in three phases. Neither part makes a mentor bookable alone, and the D18 evidence needs both. |
| Q2 | How does a slot relate to 25/50 minutes (AC3)? | **The mentor fixes 25 or 50 minutes per slot.** The price follows from the duration, and no mentor time is held and then wasted. |
| Q3 | How are slots created? | **One-off slots only**: date, start time, duration. No recurrence rules. |
| Q4 | Time zone | **Europe/Warsaw.** Times are entered and shown in Warsaw time, always labelled "(Warsaw time)", and stored as UTC instants. |
| Q5 | Slot limits | Starts fall on a **15-minute grid**. A slot is published only if it starts **≥ 2 elapsed hours** from now and on a Warsaw date **≤ today + 56 calendar days**, inclusive (as recorded in the original journal). A mentor's slots **may not overlap** (end = next start is allowed by the overlap predicate; both starts must still satisfy the grid). At most **40 open future slots** per mentor. |
| Q6 | What makes a mentor bookable? | **`isPublic` profile (S02) + both prices saved + ≥ 1 slot starting ≥ 2 hours from now.** Connect is not required here. R05 needs it only before the first payout, and E02-S04 may add a gate (see Risks). |
| Q7 | Before approval; after unpublish or role loss | **Prepare early, hide on unpublish.** Prices and slots can be set once a profile row exists, including while it awaits approval. Unpublishing, losing the role or awaiting approval hides them but keeps them, and future slots reappear on re-publish. They are deleted with the profile. |
| Q8 | A rule between the 25- and 50-minute price? | **None.** Each price is checked only against its own bounds (D09: the mentor has full control; this closes domain-foundation Q12's handoff). |
| Q9 | D18 evidence and readout | **Sticky stamp, advisory verdict.** "Published" = first bookable observation by a supported write, recorded once and never undone (normally the first bookable moment; accepted role-regrant exception below). Each non-revoked invitation gets exactly one outcome, and the batch verdict (threshold 5) is advisory, as S01's Q4a decided. |
| Q10 | Re-invited mentor whose earlier batch window is still running (raised by the review) | **Accepted as rare.** Only the latest accepted invitation is stamped, so the earlier batch records "Not published" (see Edge Cases). No multi-invitation stamping. |
| Q11 | Do unused places in the latest batch keep its D18 verdict Open? (cross-spec review) | **Yes.** Missed requires P + U + C < 5, with C = 20 − N for the latest batch only (D18: "of the first 20"). A partly sent batch has not failed yet; the copy names the unused places. Earlier batches have C = 0. |
| Q12 | May an operator action turn a Missed verdict back to Open? (cross-spec review) | **Yes, the verdict stays live and advisory** (S01 Q4a). A reissued link or a revoke-and-replace recomputes it; no batch-finalization state is added. |
| Q13 | Can a mentor delete an unbooked slot inside the 2-hour window? (cross-spec review) | **Yes, until it starts.** It is no longer offerable, so deleting it harms no one; E03-S02 adds "unless booked". |
| Q14 | Can prices ship before slots and the D18 stamp? (cross-spec review) | **No. One release.** The three phases are internal checkpoints, so no publication happens before the recorder hooks are live. |
| Q15 | Does batch 1 also wait for booking (#20)? (raised in the post-review grilling) | **Yes.** The founders send batch 1 only once E02-S02, this story and E03-S02 (#20, booking and Checkout) are live in production, so "bookable" is literally true during every D18 window. Connect (#18) is not part of the gate: R05 needs it only before the first payout (Q6). |

## 📝 Dependencies

- ⛔ **E01 Phase 4** (roles, guards, `CurrentActor`, `permissions.ts` with `mentor.workspace`,
  `defineAction`/`definePage`, `ActionResult` and Tailwind form primitives, `Clock`,
  `auth:cleanup`).
- ⛔ **E02-S01** (`MentorInvitation`, `acceptInvitationAction`, `/backend/invitations`) and
  **E02-S02** (`MentorProfile`, `isPublic`, the approval CLI with its invitation → User → profile
  lock order, `publishWindowStartedAt`, the Q12 miss rule, the profile retention cleanup) must be
  merged. This spec changes code in both (see "Changes to S01/S02 code").
- ⛔ **Domain foundation, Phases 1–2**: `@devmentor/core/money`, `app/src/domain/pricing.ts`,
  `session-duration.ts` and `OperatorSettingsService.current()`, with the seeded version 1 bounds.
- **Release gate, carried over from the lessons and S01 grilling Q9, extended by Q15.** The
  founders send batch 1 only once S02, this story **and E03-S02 (#20)** are live in production.
  Without S02/S03, D18 would measure the release schedule. Without #20, mentors would publish
  times nobody can book, and their slots would expire unbooked during the window. Nothing in
  this spec enforces the gate. S01's pre-batch note states it, and this story updates that note
  (UI/UX).
- **Unblocks:** E03-S01 (#19: list ordered by most recent published availability), E03-S02
  (#20: books a slot, snapshots the price) and the founders' D18 readout.

## 📝 Problem Statement

- **#17 acceptance criteria:**
  1. Given the bounds, when a mentor sets prices of PLN 90–600 (25 min) and PLN 180–1,200 (50
     min), then they are saved and shown on the page.
  2. A price outside those bounds is rejected with the allowed range.
  3. A published slot is offered for 25 or 50 minutes.
  4. A slot less than two hours away cannot be booked.
- **Handoffs this spec owes:**
  - **Domain foundation (Consumer contract 1):**
    - validate every written price against `current()`, read at the save;
    - never reject a stored price on display;
    - own the Q5 "outside current bounds" copy, the write granularity and the publication gate
      ("R21 requires both duration prices");
    - decide any price relationship between the durations (its Q12).
  - **S02 (its Q16 and step 10):**
    - reuse `isPublic` as the profile prerequisite;
    - define bookable publication and its timing evidence;
    - combine Q12 misses without double-counting;
    - own the D18 readout and threshold;
    - resolve what unpublish does to prices and slots.
  - **S01:** add "published" to the batch summary (its Q4a).
- **Evidence:**
  - The Python mentor states a setup limit of about twenty minutes (A03, H08 `[SYNTHETIC]`). This
    favours one form with no calendar integration.
  - H09 `[SYNTHETIC]`: a stated intention is not a published offer, so D18 must count an actual
    bookable state, not a promise.
  - A04: D22 offers scheduled help only. The copy must not promise speed (R14).

## 📝 Prior spec drift

- E01, S01, S02 and the domain foundation are **merged design specs, not implemented** (PRs
  #30, #34, #35 and #36 respectively; checked against merge commit `0ad8cfb`). The code has only
  the monorepo foundation (`packages/app/src/server/{container,health}.ts`, an empty entity
  registry). This spec designs against those specs. If they ship differently (method names,
  Cradle keys, the S02 approval lock helper), the implementation follows the shipped code and
  records the drift in its journal.
- S02 left a placeholder line, "Prices and slots come next", on `/mentor`, and the line "Not
  taking bookings yet" on `/mentors/<id>`, for this story to replace. Neither is pinned by a
  Delta requirement.
- S02's MODIFIED requirement "Every invitation asks for a bookable session within two weeks"
  shows separate, overlapping counters and explicitly no D18 verdict. This spec MODIFIES it
  again (Delta).

## 📝 Proposed Solution

1. **Prices: one row per profile, both prices in one form.** A mentor saves both prices
   together, because R21 makes both mandatory. The save reads `OperatorSettingsService.current()`
   at that point and calls `assertPriceWithinBounds` for each duration. Stored prices are never
   re-validated on display (foundation Q5). If a stored price is outside the current bounds, the
   editor shows a notice, and the next save must bring both prices inside.
2. **Slots: one-off rows.** Each slot has a start (`timestamptz`) and a duration of 25 or 50
   minutes. The mentor enters a date and time in Warsaw time. A core helper converts it to an
   instant and rejects the non-existent and ambiguous wall times around DST changes. Limits (Q5)
   are checked while holding the mentor's lock. A mentor can delete a future slot; E03 adds
   "unless booked".
3. **Offerable vs. bookable (one place each, in `app/src/domain/session-timing.ts`).**
   - `isOfferable(slot, now)` means `startsAt ≥ now + 2 h`, inclusive (R14). The public page
     filters with it, and #20 must call the same predicate when it books.
   - `isBookable` means S02's `isPublic` and stored prices and at least one offerable slot.
   - Time can only make a mentor *less* bookable, because slots move from offerable to past.
     The listed content/approval/acceptance writes can make a mentor bookable, so the stamp
     needs no background job for time progression. Role re-grant is the accepted exception
     below; the next supported write records it, rather than claiming the earlier instant.
4. **D18 stamp written by a supported write that observes the mentor bookable.** After each
   listed write, the writer calls `MentorBookability.recordIfBookable(tx, userId, now)` in
   the same transaction. Those writes are a price save, a slot publish, an S02 profile
   (re-)publish, an S02 approval, and an S01 acceptance of a re-invitation. If the mentor is now
   bookable, the call sets `firstBookableAt = now` on their **latest accepted invitation** when
   that column is null (Q9: sticky). Storing the stamp on the invitation follows S02's
   `publishWindowStartedAt`: it survives profile deletion and user anonymization, which S01
   keeps as the D18 record.
5. **D18 outcome per invitation, verdict per batch** (pure function, `d18-outcome.ts`). It
   derives from `acceptedAt`, `publishWindowStartedAt`, `firstBookableAt`, the S01 status and
   `now`. See Architecture for the exact rules.

**Alternatives rejected:**
- *Weekly availability rules expanded into slots (Cal.com, Calendly):* the biggest scope
  (exceptions, holidays, expansion horizon, re-expansion after edits), and no interview asks for
  it. Rejected by Q3. A later "repeat weekly" helper can create one-off rows without changing
  the model.
- *A slot offering both durations (Q2):* holds 50 minutes, wastes half on a 25-minute booking, and
  makes the price depend on the mentee's choice instead of the slot.
- *Per-mentor time zone with mentee-local display (Q4):* needs a profile field, client-side
  rendering and a hydration-safe time display, for a PLN-only Polish beachhead.
- *Computing "published" from current data at readout time:* slots expire and profiles get
  deleted, so the answer would change after the fact. Q9 chose a sticky stamp.
- *Stamping on a mentor-level row (pricing):* it would be deleted with the profile (Q7 cascade),
  which erases D18 evidence the founders still need.
- *A PostgreSQL exclusion constraint (`btree_gist`) for overlaps:* this would add an extension
  and SQL invisible to the MikroORM snapshot. Every slot write already holds the mentor's User
  lock, and the 40-slot cap needs that lock anyway, so the overlap check runs under the same lock.
- *Auditing price/slot edits:* these are high-frequency mentor content, like S02's unaudited
  edits. The D18 stamp is the one fact the founders need.

**Market check:**
- **Cal.com/Calendly:** they store UTC instants plus a schedule time zone, use a "minimum notice"
  (our two-hour R14) and a rolling "future limit" (our eight weeks), with buffers and slot
  intervals. We take the instants, the minimum notice, the horizon and the interval (15-minute
  grid). We skip buffers (Q5) and recurring schedules (Q3).
- **Topmate/MentorCruise:** they show the price next to each offering, before sign-in. We show
  both prices and each slot's price on the public page, so the mentee reads the amount before
  anything else (H07 `[SYNTHETIC]`).
- **Preply/Codementor:** they show "responds within …" speed badges. We do not (R14, A04).

## 📝 Architecture

```mermaid
flowchart LR
  classDef new fill:#2f6feb,color:#fff,stroke:#1b4fb0
  classDef dep fill:#e5e7eb,color:#111,stroke:#9ca3af
  classDef later fill:#fff,color:#111,stroke:#9ca3af,stroke-dasharray:4
  page["/mentor/offer\n(prices + open times)"]:::new
  acts["savePrices / publishSlot / deleteSlot\n(defineAction, mentor.workspace)"]:::new
  svc["MentorOfferService (scoped)"]:::new
  rec["MentorBookability\n(recordIfBookable, isBookable)"]:::new
  lock["withMentorLock (extracted from S02 approve)"]:::new
  timing["domain: session-timing\n(isOfferable, limits)"]:::new
  zoned["core: zoned-time"]:::new
  d18["d18-outcome (pure)"]:::new
  pub["/mentors/[profileId] (S02)"]:::dep
  prof["MentorProfileService (S02)\nsave / approve"]:::dep
  inv["Invitations (S01)\naccept / batch summary"]:::dep
  settings["OperatorSettingsService (foundation)"]:::dep
  e03["E03-S01 list / E03-S02 booking"]:::later
  page --> acts --> svc
  svc --> lock
  svc --> settings
  svc --> timing
  svc --> zoned
  svc --> rec
  prof --> lock
  prof --> rec
  inv --> rec
  inv --> d18
  pub --> svc
  e03 -.-> timing
  e03 -.-> svc
```

There are two new scoped registrations: the offer service and the recorder used by S02/S01. The time rules
live in one pure module that E03 reuses. Everything goes through the existing E01, S02 and
foundation primitives.

### Package placement

| Package | New / changed code |
|---|---|
| `core` | `zoned-time.ts` → entry point `@devmentor/core/zoned-time`: `zonedLocalToInstant(date: "YYYY-MM-DD", time: "HH:MM", timeZone): { ok: true; instant: Date } \| { ok: false; reason: "invalid" \| "nonexistent" \| "ambiguous" }`, `formatInZone(instant, timeZone, parts)`. Uses `Intl.DateTimeFormat` only. No dependency. |
| `db` | entities `mentor-pricing.ts`, `mentor-slot.ts` (registered); `MentorInvitation` + `firstBookableAt`; migrations `mentor-pricing`, `mentor-slot`, `invitation-first-bookable` |
| `app/src/domain/` | `d18-outcome.ts` (pure and client-safe; needs no server data); `session-timing.ts`: `PLATFORM_TIME_ZONE = "Europe/Warsaw"`, `BOOKING_MIN_LEAD_MINUTES = 120`, `SLOT_GRID_MINUTES = 15`, `SLOT_HORIZON_DAYS = 56` (Warsaw calendar days), `MAX_OPEN_SLOTS = 40`, `slotEnd(slot)`, `isOfferable(startsAt, now)`, `isBookable({ profilePublic, hasPrices, slots }, now)`. Pure, client-safe (foundation lint block). |
| `app/src/server/mentor-offer/` | `mentor-offer-service.ts`, `offer-input.ts` (zod), `offer-errors.ts`, `mentor-bookability.ts`; each module starts with `import "server-only"` (AGENTS.md) |
| `app/src/server/mentor-profile/` (S02) | `mentor-lock.ts` (`withMentorLock`) extracted from `approve` (behaviour-preserving); `save` and `approve` run inside it and call `recordIfBookable` |
| `app/src/server/invitations/` (S01) | `accept` calls `recordIfBookable`; the batch summary uses `d18-outcome` |
| `app/src/app/(frontend)/mentor/` | `page.tsx` card replaces "Prices and slots come next"; `offer/page.tsx`, `offer/actions.ts`, `offer/_components/` |
| `app/src/app/(frontend)/mentors/[profileId]/page.tsx` | "Sessions" block replaces "Not taking bookings yet" |
| `app/src/app/(backend)/backend/invitations/` | D18 row outcome and batch verdict (shadcn components) |
| `app/src/cli/auth-cleanup.ts` | one more bounded rule: delete slots that started more than 30 days ago |

There are no new dependencies, env vars, Route Handlers, permissions or npm scripts.

### `withMentorLock(em, userId, work)` (extracted from S02 `approve`)

S02's approve already implements the global lock order **invitation → User → profile**:
1. select the latest accepted invitation (`acceptedAt DESC, id DESC`) and lock it;
2. lock User;
3. re-read the latest accepted invitation, and retry the whole transaction if it changed;
4. give up after 3 attempts.

This spec moves those steps into a wrapper that **owns the transaction and the retry**:
`withMentorLock(em, userId, (tx, locked) => …)` opens `em.transactional`, takes the locks, calls
`work` with `locked = { invitation | null, user }`, and, when the latest invitation changed, rolls
back and re-runs the whole attempt (callback included). After 3 attempts it throws
`MentorBusyError`. A helper called inside a caller's transaction could not restart it.
`approve` keeps its `profile_busy` mapping, so behaviour is unchanged and pinned by S02's race
tests. S02's `save`, which locked only User, now runs inside `withMentorLock` too, because it may
stamp the invitation. Every writer in this spec does the same. S01 `accept` keeps its own
locking (the accepted invitation, then User), which already follows the same order. Taking the invitation row lock after User
would deadlock against `approve`; the lock order prevents it. Exhaustion in the new actions →
`MentorBusyError` → `fail("busy", "Someone else changed your account at the same moment. Try again.")`.

### `MentorOfferService` (scoped; `Pick<Cradle, "em" | "clock" | "operatorSettings" | "mentorProfile" | "mentorBookability">`)

All writes run inside `withMentorLock`, on its transactional EM. Each takes `now =
clock.now()` **once, after the locks**, and uses that instant for every time check and for the
stamp. Inside the lock they re-check that the actor holds `mentor` (`ForbiddenError`, no
writes) and that a profile row exists (`ProfileRequiredError`, code `profile_required`, 409,
"Create your profile first."). The service keys everything by `actor.userId` and its profile;
the client never sends a profile id.

- **`getOwn(actor, now)`** returns (no profile → `profileRequired`, without a settings read):
  - profile status (S02) and prices as `Money`;
  - the current `OperatorSettings` (for the range hints), or `settingsUnavailable: true` only
    for `SettingsMissingError`; other errors propagate through the normal error boundary;
  - `outsideBounds` per duration, from `!isPriceWithinBounds` (foundation Q5), or unknown
    when settings are unavailable (no invented bounds or fee);
  - future slots, ascending, with `offerable`;
  - `bookable` and the reason it is not, the first that applies: *profile not public*, *no
    prices*, *no open time at least 2 hours ahead*.
- **`savePrices(actor, { price25, price50 })`:**
  1. lock, then re-check the role and the profile;
  2. read `operatorSettings.current()` on the transactional EM, after the locks, as a fresh read
     (foundation contract 4; if the shipped service is bound to the request EM, add an optional
     `em` argument additively and test it);
  3. call `assertPriceWithinBounds` for 25, then 50, collecting both errors;
  4. upsert the `mentor_pricing` row;
  5. call `recordIfBookable(tx, userId, now)`.

  A no-op save still validates. Domain errors map to `ActionResult` field errors
  (`price25`/`price50`).
  A bounds change committed after this settings read may precede the price-save commit;
  the save uses its observed bounds (foundation contract 1), then Q5 applies to the stored
  prices. A deterministic integration test pauses after the old-bounds read, commits new
  bounds in another transaction, resumes the save and asserts this result.
- **`publishSlot(actor, { date, time, duration })`:**
  1. Parse the input with zod. Convert date and time with
     `zonedLocalToInstant(…, PLATFORM_TIME_ZONE)` and check the 15-minute grid (no clock needed).
  2. Lock, take `now`, and re-check the role and the profile. Then check both boundaries against
     that `now`: `startsAt ≥ now + 120 min`, and the slot's Warsaw date ≤ today's Warsaw date + 56.
     These are calendar days, so the rule matches the date picker and DST does not shift it.
  3. Count the mentor's slots with `startsAt > now`. If the count is already 40, refuse with
     `slot_limit`.
  4. Check overlaps against all of the mentor's slots that end after `now`:
     `existing.start < new.end AND existing.end > new.start`. If one overlaps, refuse with
     `slot_overlap`, naming that slot's Warsaw time (earliest start, then id, if several).
     Compare UTC instants with half-open intervals `[start, end)`; `end = start + duration ×
     60,000 ms` is elapsed time even across DST or Warsaw midnight. Every future slot counts
     for overlap/cap, including slots hidden because prices or approval are missing.
  5. Insert the slot, then call `recordIfBookable(tx, userId, now)`.
- **`deleteSlot(actor, slotId)`:** lock, take `now`, then delete the slot only if it belongs to the actor's
  profile and starts in the future. An unknown slot, someone else's slot or a past slot all give
  `fail("not_found")`. Deleting writes no stamp. **E03-S02 contract:** a booked slot cannot be
  deleted, and the booking adds that check under the same lock.
- **`findPublicOffer(profileId, now)`** is called by the public page only after S02's
  `findPublic` has allowed the read. It returns:
  - `{ prices: null }` when there are no prices;
  - otherwise both prices, plus the offerable slots in ascending order, each with its price for
    its duration.

  For an owner or operator preview of a non-public profile, it returns the same data with
  `preview: true`, so the mentor can see what will show.

### `MentorBookability` (scoped)

- **`isBookable(tx, userId, now)`** runs one query on the given EM:
  - the profile is public (S02's predicate: published, approved, owner holds `mentor`);
  - a `mentor_pricing` row exists;
  - `EXISTS` a slot with `starts_at >= now + interval '120 minutes'`.

  This spec introduces the SQL form of S02's single-profile `isPublic`. As S02 requires, a unit
  test on shared fixtures asserts that it agrees with S02's `isPublic` and with the pure
  `isBookable`. E03-S01 adds the list form next to it.
- **`recordIfBookable(tx, userId, now)`** is called with the invitation and User rows already
  locked, by `withMentorLock` or by S01 `accept`'s own locking.
  - The caller passes the `now` of its own writes, so approval and acceptance stamp exactly the
    instant they stamp the window.
  - It first calls `await tx.flush()`. MikroORM does not flush pending unit-of-work changes
    before a raw query, and the SQL check must see the pricing upsert, slot insert, approval or
    role grant. A unit test with a recording EM fails if `execute` runs before `flush`.
  - If `isBookable` holds and the locked latest accepted invitation has a window
  (`publishWindowStartedAt` set) and no `firstBookableAt`, it sets `firstBookableAt = now`.
  Otherwise it does nothing: no invitation, window not started, or already stamped. It never
  stamps an older invitation (S02's rule), and it writes no audit event; the column is the record.
  A failure rolls back the whole write that called it.
- **Hooks:**
  - `savePrices` and `publishSlot`;
  - S02 `save` (a re-publish of an approved profile can complete the predicate);
  - S02 `approve` (approval sets `approvedAt` and the window at the same instant; if prices and
    an offerable slot already exist, `firstBookableAt` equals `publishWindowStartedAt`);
  - S01 `accept` (a re-invited mentor who is already bookable: window and stamp both equal
    `acceptedAt`).

  **Not hooked:** E01 role re-grant. `RoleService` stays free of mentor knowledge (S02 Q14). The
  mentor's next write stamps instead (Edge Cases).

### D18 outcome (`app/src/domain/d18-outcome.ts`, pure)

Inputs are `revokedAt`, `acceptedAt`, `publishWindowStartedAt`, `firstBookableAt`, `expiresAt`,
`createdAt`, `anonymizedAt` and one `now`. Derive pending using S01's effective validity:
unaccepted, non-revoked, not anonymized, and `now < min(expiresAt, createdAt + 104 × 24 h)`.
The hard PII cutoff closes a link even if cleanup has not run. Do not accept a caller's stale
status label. Revoked invitations have no outcome and are excluded before counting.

Exactly one outcome per **non-revoked** invitation, the first that applies (S01 Q2's
denominator). D = the UTC acceptance date and W = `publishWindowStartedAt`; S02's calendar-date
rule is unchanged.

| # | Outcome | Rule | Final? |
|---|---|---|---|
| 1 | **Not accepted** | `acceptedAt` null. Undecided only while the link is pending (valid and unexpired); an expired or anonymized link is final. A founder's "New link" makes it pending (undecided) again, so a verdict can move from Missed back to Open | no while pending, yes otherwise |
| 2 | **Q12 miss** | accepted, and (W null and today (UTC) ≥ D + 14) or (W's UTC date ≥ D + 14). Sticky, and wins even if the mentor publishes later (S02 Q12, D31.3) | yes |
| 3 | **Published in time** | `firstBookableAt` set and `firstBookableAt < W + 14 × 24 h` | yes |
| 4 | **Not published** | W set and `now ≥ W + 14 × 24 h`, without outcome 3, including a stamp at or after the deadline ("published late") | yes |
| 5 | **Open** | otherwise: the window is running, or has not started and fewer than 14 days have passed | no |

The batch verdict uses N = non-revoked invitations, P = published in time, U = undecided
(open, plus pending not-accepted), and the threshold `D18_THRESHOLD = 5` (D18). The batch
summary also takes `isLatestBatch`: S01 only allows creation into the latest batch. Let C be
`20 - N` for that batch, otherwise 0. C is remaining invitation capacity, **not** another
outcome or part of N. This is a current advisory assessment: a later reissue or explicit
revocation/replacement can reopen it; "final" above means resolved under current link/window
evidence, not immune to an operator action.
- **Met:** P ≥ 5.
- **Missed:** P + U + C < 5.
- **Open:** otherwise.

Thus an empty latest batch and one with four pending invitations are Open; a closed earlier
batch with four possible successes is Missed. No new batch-finalization state is introduced.
Read latest-batch identity and aggregates in one database statement/snapshot, with one `now`,
so concurrent `startBatch` cannot mix old capacity with new batch membership.

The verdict is advisory (S01 Q4a). Nothing blocks a new batch.

- The counts are a partition. Their sum equals N, and a unit test asserts this for every
  generated combination. Each invitation sits in exactly one row, so S02's overlap between
  "Q12 miss" and "deadline elapsed" disappears (outcome 2 wins).
- The S02 row texts stay for context ("Window not started: accepted N days ago" with the profile
  reason, the publish-by date). This spec adds the outcome badge.

## 📝 Data Model

| Entity (table) | Fields | Constraints / notes |
|---|---|---|
| `MentorPricing` (`mentor_pricing`) | `...baseProperties`, `profile` → MentorProfile, `currency` text, `price25Minor` int, `price50Minor` int | unique `profile`; FK **on delete cascade** (Q7: deleted with the profile, so S02's self-delete, 90-day cleanup and user cascade cover it). Checks: `currency = 'PLN'`; each price `% 100 = 0` and between 100 and 10,000,000 (the foundation's technical cap). **No bounds check in the database:** bounds are versioned and Q5 keeps saved prices valid when bounds change. |
| `MentorSlot` (`mentor_slot`) | `...baseProperties`, `profile` → MentorProfile, `startsAt` timestamptz, `durationMinutes` smallint | FK on delete cascade; unique `(profile_id, starts_at)` (it also serves as the lookup index). Checks: `duration_minutes in (25, 50)`; `extract(epoch from starts_at) % 900 = 0` on the numeric value, with no cast that would round away fractional seconds (a 15-minute grid in UTC equals Warsaw's grid, because Warsaw offsets are whole hours). The overlap rule, the cap and the time window are enforced by the service under lock (Proposed Solution). There is no status column: E03-S02 adds booking state with its own entity or column. |
| `MentorInvitation` (S01) + `firstBookableAt` | `first_bookable_at` timestamptz? | Check: `first_bookable_at IS NULL OR (publish_window_started_at IS NOT NULL AND first_bookable_at >= publish_window_started_at)`. Set once by `recordIfBookable`, never cleared, and kept through S01's anonymization (it is a date, like `acceptedAt`). |

- **Ownership through the profile.** Prices and slots hang off `MentorProfile`, which is unique
  per user. "Delete profile" (S02) therefore also deletes prices and slots. A recreated profile
  starts empty, and its new id and URL match S02's "old link stays dead". S02's confirmation copy
  changes accordingly (UI/UX).
- **Retention.**
  - Prices and future slots live as long as the profile (S02 Q7/Q15: up to 90–92 days after the
    role is lost, or until the mentor deletes the profile).
  - Past slots are not shown anywhere. `auth:cleanup` deletes slots that started **more than 30
    days ago**, at most 10 × 1,000 per run, and reports counts only. The 30 days let founders
    answer support questions during a batch. E03-S02 must exclude booked slots from this rule.
  - `firstBookableAt` follows S01's invitation retention (kept, so batch history is stable).
- **Personal data.** Prices and availability are information about an identifiable mentor that
  the mentor chose to publish. They are low sensitivity, but slots reveal when someone is free.
  They are shown only while the profile is public, never logged, and never copied into audit
  `data`. S02's GDPR release gate (#32) covers the privacy notice; this story adds the line "Your
  prices and open times are shown on your page while it is public."
- **Migrations:** three, one per phase, each generated from the entities, with checks declared
  through the entity `checks` option (foundation lesson: a check missing from the snapshot
  vanishes on regeneration). All are additive. `down()` drops them, which is safe only before
  E03 bookings reference slots.

```mermaid
flowchart LR
    classDef newEntity fill:#2f6feb,color:#fff,stroke:#1b4fb0
    classDef existingEntity fill:#e5e7eb,color:#111,stroke:#9ca3af
    entity_1["MentorPricing"]:::newEntity
    entity_2["MentorSlot"]:::newEntity
    entity_3["MentorProfile (S02)"]:::existingEntity
    entity_4["User (E01)"]:::existingEntity
    entity_5["MentorInvitation (S01, + firstBookableAt)"]:::existingEntity
    entity_6["OperatorSettingsVersion (foundation)"]:::existingEntity
    entity_3 -->|"1-0..1 (cascade)"| entity_1
    entity_3 -->|"1-n (cascade)"| entity_2
    entity_4 -->|"1-0..1 (cascade)"| entity_3
    entity_4 -->|"1-n (acceptedBy, set null)"| entity_5
    entity_1 -.->|"validated against at save (no FK)"| entity_6
```

`MentorPricing` has no foreign key to `OperatorSettingsVersion`: prices are validated at save and
never snapshotted. The booking snapshot (#20) references the version.

## 📝 API Contracts

| Entry | Access | Input (zod) | Result |
|---|---|---|---|
| `savePricesAction` | `mentor.workspace` | `price25`, `price50`: strings, each through `parseWholePln` | redirect `/mentor/offer?saved=prices` / `fail(validation_error \| profile_required \| busy \| settings_missing)` with `fieldErrors.price25/price50` carrying `InvalidAmountError` or `PriceOutOfBoundsError` messages |
| `publishSlotAction` | `mentor.workspace` | `date` `^\d{4}-\d{2}-\d{2}$`, `time` `^\d{2}:\d{2}$`, `duration` `"25" \| "50"` | redirect `/mentor/offer?saved=slot` / `fail(validation_error \| slot_overlap \| slot_limit \| profile_required \| busy)` |
| `deleteSlotAction` | `mentor.workspace` | `slotId` uuid | redirect `/mentor/offer?saved=deleted` / `fail(not_found \| busy)` |
| `/mentor/offer` | `mentor.workspace` (`definePage`) | — | page |

Field errors (complete sentences; amounts via `formatMoney`, times via `formatInZone`):

| Code / field | Message |
|---|---|
| `price25`, not whole PLN | "Enter a whole amount in PLN, e.g. 150" (foundation `InvalidAmountError`) |
| `price25`, out of bounds | "The 25-minute price must be between PLN 90 and PLN 600." (foundation `PriceOutOfBoundsError`; amounts from the bounds read at the save) |
| `date`/`time`, invalid | "Enter a date and a start time." |
| `time`, off-grid | "Start times are on the quarter hour (:00, :15, :30, :45)." |
| `time`, nonexistent | "This time does not exist in Warsaw: clocks go forward that night." |
| `time`, ambiguous | "This time happens twice in Warsaw when clocks go back. Pick another time." |
| `time`, too soon | "A time must start at least 2 hours from now." |
| `date`, too far | "You can publish times up to 8 weeks ahead." |
| `slot_overlap` | "This overlaps your time on Tue 15 Dec, 18:00–18:50 (Warsaw time)." |
| `slot_limit` | "You have 40 open times. Delete one to add another." |
| `profile_required` | "Create your profile first." |

`settings_missing` gets the generic error "Prices cannot be saved right now." The service fails
closed (foundation) and logs nothing that identifies the mentor.

## 📝 UI/UX

Mentor and public pages are under `(frontend)` and use Tailwind utilities with E01's `ActionForm`/`Field`/
`SubmitButton`/`FormMessage`. Each `<time>` carries an ISO `datetime`. Times read like "Tue 15 Dec
2026, 18:00–18:25 (Warsaw time)". When the offset changes within a slot, label both endpoints
with date, time and numeric UTC offset; use this form also when either endpoint is ambiguous; e.g. "Sun 28 Mar 2027, 01:45 UTC+01:00–03:10
UTC+02:00 (Warsaw time)" for 25 elapsed minutes. Ambiguous start inputs are rejected, but an end can fall in the
repeated hour. Cross-midnight ranges include the end date. Duration is always elapsed minutes.

**`/mentor` card** (replaces "Prices and slots come next"): "Prices and times" with one status line
and a link "Set prices and times" → `/mentor/offer`.
- Bookable: "Bookable: your page shows N open times."
- Otherwise the first missing piece: "Not bookable yet: your profile is awaiting approval" / "…
  is not public" / "… add your prices" / "… add a time at least 2 hours ahead".
- S02's publish-by line stays, and gains "Published on <date> (UTC)" once the invitation is
  stamped.

**`/mentor/offer`:**
- No profile row: only "Create your profile first" → `/mentor/profile`.
- **Prices:** two fields, "25-minute session (PLN)" and "50-minute session (PLN)". Each has the
  hint "Allowed: PLN 90 – PLN 600" from the current settings, and both are prefilled with the
  stored values. Below them: "This is the total the mentee pays. DevMentor keeps a 20% fee; you
  receive the rest." The fee comes from current settings via the foundation's `settings-format`,
  and the line restates foundation Q3. One button: "Save prices".
- **Q5 notice** (`role="status"`, per out-of-bounds price): "Your 25-minute price, PLN 80, is
  outside the current range (PLN 90 – PLN 600). It stays on your page and can still be booked.
  When you next save your prices, choose one inside the range."
  This describes the future booking contract; until #20 ships, use "It stays on your page
  at this price. Booking opens soon." instead of "can still be booked".
- **Settings unavailable:** show stored prices and the times editor, with "Prices cannot be
  saved right now." Disable Save prices and omit unknown range hints, fee and outside-bounds
  notices. Crafted saves still fail closed. Public stored-price reads never load settings.
- **Open times:** a form with date (`type="date"`, min today and max today + 56 in Warsaw), time
  (`type="time"`, `step="900"`), duration radios "25 min" / "50 min", and the button "Publish
  time". Hint: "Times are in Warsaw time. Mentees can book a time until 2 hours before it
  starts."
  - The list shows future slots, grouped by Warsaw date, each with duration, price (when set) and
    "Delete". Slots under 2 hours away show "Closed for booking" and keep Delete until their
    start (`startsAt > now`); at/past start they are omitted. The service rechecks under lock.
  - Empty state: "No open times yet."
- **Visibility banner** when the profile is not public: "Your prices and times are not shown yet:
  <S02 status reason>." This is Q7: prepare early.

**`/mentors/[profileId]`** (S02 page): the "Sessions" block replaces "Not taking bookings yet".
- No prices: "Not taking bookings yet." (S02 copy kept).
- Prices: "Text sessions in DevMentor" (R03), "25 min · PLN 150" and "50 min · PLN 280", "Price
  is the total you pay."
- Open times (Warsaw time): up to 40 offerable slots as a list grouped by day, each "18:00–18:25 ·
  25 min · PLN 150". With none: "No open times right now."
- Until E03-S02 ships, the list is not interactive, with the line "Booking opens soon." E03-S02
  replaces that line with booking controls.
- The page makes no speed promise ("available now", "responds within") (R14), and shows no
  session count or rating (S02 requirement). It stays dynamic (`connection()`), so the two-hour
  filter uses the request time.

**`/backend/invitations`** (shadcn `Badge`, `Table`):
- Each row gets an outcome badge: Published in time (date), Q12 miss, Not published (or
  "Published late, <date>"), Open, Not accepted.
- Each batch summary gets the five counts, labelled "D18 outcomes (each invitation once, of N
  invited)". It replaces S02's three overlapping counters.
- The verdict reads:
  - "D18 met: P of N published within two weeks."
  - "D18 missed: at most X possible successes in this batch (threshold 5), including C unused
    places. D18: pause further
    invitations and interview decliners before more mentor-side stories."
  - "D18 open: P published, U undecided, C invitation places still available."
  Here X = P + U + C; P includes successes already achieved, U current invitees who can still
  succeed and C unused places. C is a separate capacity hint and never changes outcome totals.
- S01's denominator labels stay unchanged.
- **S01 pre-batch note (Q15)**, shown before batch 1 is started, now reads: "Send batch 1 links
  only once mentors can publish and mentees can book sessions (E02-S02, E02-S03 and E03-S02
  live). The two-week clock starts when a founder approves the mentor's profile." This also
  corrects S01's original "starts when a mentor accepts" to D31's approval start.

**S02 copy changed:**
- The delete confirmation checkbox reads "I understand this deletes my profile, prices and open
  times, and its address".
- The consent note gains "Your prices and open times are shown on your page while it is public."

## 📝 Delta

### Capability: mentor-offer

#### ADDED Requirement: A mentor sets both prices within the current bounds
The system SHALL let a user holding `mentor` who has a profile save a 25-minute and a 50-minute
whole-PLN price together. It SHALL validate each against the operator bounds read at the save,
and refuse the save with the allowed range when either price is outside them.

##### Scenario: Prices at the bounds
- WHEN the current bounds are PLN 90–600 and PLN 180–1,200, and a mentor saves 90 and 1,200
- THEN both are stored as 9000/120000 grosze, and the public page of the approved profile shows
  "25 min · PLN 90" and "50 min · PLN 1,200"

##### Scenario: Price outside the bounds
- WHEN a mentor saves 25-minute PLN 601 or 50-minute PLN 179
- THEN the save fails with "The 25-minute price must be between PLN 90 and PLN 600." or "The
  50-minute price must be between PLN 180 and PLN 1,200." on that field, and the stored prices
  are unchanged

##### Scenario: Not a whole amount
- WHEN a mentor enters `149.50`
- THEN the field shows "Enter a whole amount in PLN, e.g. 150" and nothing is stored

##### Scenario: Bounds narrowed after saving
- WHEN a mentor saved PLN 90 and a founder then sets the 25-minute bounds to 100–600
- THEN the public page still shows PLN 90, the editor shows the outside-current-range notice, and
  the next save with 90 is refused while 100 is accepted

##### Scenario: Bounds change between reading the form and saving
- WHEN a founder commits narrower bounds after the mentor's form rendered but before their save
  reads the settings
- THEN the save is validated against the new bounds

#### ADDED Requirement: A mentor publishes one-off 25- or 50-minute slots
The system SHALL let a mentor with a profile publish a slot by Warsaw date, start time and a
duration of 25 or 50 minutes. It SHALL refuse a start that is off the quarter hour, does not
exist or is ambiguous in Warsaw, is less than 2 hours away or on a Warsaw date more than 56 days after today, overlaps another
of their slots, or would exceed 40 open future slots. A mentor SHALL be able to delete their own
future slot.

##### Scenario: Publish a slot
- WHEN the fixed clock is 2026-12-01 12:00Z and a mentor publishes 2026-12-15, 18:00, 50 minutes
- THEN a slot is stored at 17:00Z with duration 50, and `/mentor/offer` lists "Tue 15 Dec 2026,
  18:00–18:50 (Warsaw time)"

##### Scenario: Overlap
- WHEN that slot exists and the mentor publishes 18:30 the same day, 25 minutes
- THEN it fails with `slot_overlap` naming 18:00–18:50; publishing 19:00 succeeds, while 18:50
  fails the quarter-hour grid. Pure overlap tests separately prove end = next start is allowed;
  two 25/50-minute slots with grid-valid starts cannot touch exactly

##### Scenario: Too soon, too far, off-grid, cap
- WHEN the fixed clock is 2026-12-01 12:00Z and the mentor publishes a time 1 h 45 min ahead, on the Warsaw date today + 57, at 18:10
  (crafted request), or a 41st open future slot
- THEN each fails with its message and stores nothing; exactly 2 h ahead, and 23:45 on the Warsaw
  date today + 56, succeed

##### Scenario: DST change
- WHEN the fixed clock is 2027-03-01 12:00Z for 2027-03-28 02:30, or 2027-10-01 12:00Z
  for 2027-10-31 02:30, and the mentor publishes that Warsaw time
- THEN the first fails as nonexistent and the second as ambiguous
- WHEN they publish 2027-03-28 01:45 for 25 minutes (March clock above)
- THEN start is 00:45Z and end is 01:10Z (03:10 Warsaw, UTC+02:00); overlap and lead-time
  checks use UTC instants, and the display distinguishes the changed offsets
- WHEN they publish 2027-10-31 01:45 for 25 minutes (October clock above)
- THEN start is 2027-10-30 23:45Z and end is 2027-10-31 00:10Z (02:10 UTC+02:00);
  the end is labelled with its offset although that local hour occurs twice

##### Scenario: Concurrent publishes
- WHEN two overlapping publishes for the same mentor run at once
- THEN exactly one slot is stored and the other request fails with `slot_overlap`

##### Scenario: Delete a slot
- WHEN the mentor deletes their future slot
- THEN it disappears from the editor and the public page; deleting another mentor's slot id
  returns `not_found` and changes nothing

#### ADDED Requirement: Only slots starting at least two hours from now are offered
The system SHALL offer on the public page only those slots that start at least 2 hours after the
request time.

##### Scenario: Two-hour boundary
- WHEN a page is rendered at 16:00 Warsaw time and the mentor has slots at 18:00 and 17:45
- THEN only the 18:00 slot is listed, and the editor marks the 17:45 slot "Closed for booking"
  (unit tests also pin `isOfferable` at exactly 2 h and 2 h − 1 ms with a fixed clock)

#### ADDED Requirement: Prices and slots follow the profile's visibility
The system SHALL let a mentor prepare prices and slots while the profile is unpublished or
awaiting approval, show them only while the profile is public, and delete them with the profile.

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

#### ADDED Requirement: The first bookable moment is recorded once
The system SHALL record on the mentor's latest accepted invitation, once, the time at which the
mentor is first observed bookable by a supported write hook: public profile, both prices, and
at least one slot starting at least 2 hours ahead. Normally this is the first bookable moment;
for the accepted role-regrant exception it is the next supported write, never backdated.
It SHALL never clear or move that time. These scenarios require the latest invitation's
publish window to exist; CLI-granted mentors with no invitation receive no stamp.

##### Scenario: Slot completes the offer
- WHEN an approved mentor with prices publishes their first offerable slot at time T
- THEN `first_bookable_at = T` on their latest accepted invitation

##### Scenario: Approval completes the offer
- WHEN a mentor prepared prices and an offerable slot and a founder approves the profile at A
- THEN `publish_window_started_at = first_bookable_at = A`

##### Scenario: Sticky
- WHEN the mentor later deletes every slot, unpublishes, or deletes the profile
- THEN `first_bookable_at` is unchanged

##### Scenario: Write that rolls back
- WHEN the slot insert's transaction fails after the stamp
- THEN neither the slot nor the stamp is stored

### Capability: mentor-invitations

#### MODIFIED Requirement: Every invitation asks for a bookable session within two weeks
The system SHALL show the invitee, before and after acceptance, the ask to publish at least one
bookable session within 14 days after a founder approves their profile. It SHALL start that
window once, at the first approval of the accepted mentor's profile (or at acceptance if the
profile is already approved), and never move it. It SHALL show the operator each acceptor's
publish-by date, or that the window has not started. It SHALL show the mentor on `/mentor` the
date they first published a bookable session. It SHALL show the operator, for each
non-revoked invitation, exactly one D18 outcome: not accepted, Q12 miss (no window within 14 days
of acceptance), published in time, not published, or open. For each batch it SHALL show the
outcome counts, which sum to the non-revoked total, and an advisory D18 verdict with threshold 5.

##### Scenario: Ask and deadline
- WHEN an invitee accepts on UTC date D and a founder approves their profile on UTC date
  D < A < D + 14, with no prices or slots yet
- THEN the invite page and button asked them to publish within 14 days of profile approval with no
  date; until A, `/mentor` says the window starts at approval and `/backend/invitations` shows
  "Window not started: accepted N days ago" with outcome Open; from A, both show "by A + 14 days (UTC)"

##### Scenario: Window is not reset
- WHEN the mentor deletes their approved profile and a founder approves a new one on a later date
- THEN the publish-by date stays A + 14 days

##### Scenario: Already approved at acceptance
- WHEN a former mentor whose approved profile still exists accepts a new invitation on date D
- THEN the window starts at D, and the publish-by date is D + 14 days; if they are bookable at
  acceptance, the invitation is also stamped published at D

##### Scenario: Published in time
- WHEN a mentor with window start W whose UTC date is before D + 14 becomes bookable
  at W + 13 days 23 h (D is their UTC acceptance date)
- THEN their outcome is "Published in time" with that date, and `/mentor` shows "Published on
  <that date> (UTC)"; both stay so after they delete all slots

##### Scenario: Deadline passes
- WHEN W + 14 × 24 h passes without a stamp (E2E: first back-date `accepted_at` 20 days, then
  `publish_window_started_at` 15 days)
- THEN the outcome is "Not published", the mentor keeps their role, and a later stamp shows
  "Published late" without changing the outcome

##### Scenario: No window 14 days after acceptance
- WHEN a mentor accepted on UTC date D has no approved profile on D + 13 and on D + 14
- THEN on D + 13 the outcome is Open; on D + 14 it is "Q12 miss" with the current profile reason
- WHEN a founder approves on D + 20 and the mentor becomes bookable on D + 21
- THEN the mentor sees "Publish a bookable session by D + 34 (UTC)", and the outcome stays
  "Q12 miss", counted once

##### Scenario: Batch verdict
- WHEN a batch has 20 non-revoked invitations with 5 published in time
- THEN the summary shows "D18 met"; with 2 published in time, 3 open and the rest final, it
  shows "D18 open"; once at most 4 can still publish in time, it shows "D18 missed" with the
  pause-and-interview line, and nothing blocks a new batch
- WHEN the latest batch is empty, or has four pending invitations and sixteen unused places
- THEN it shows Open, with outcome counts 0 or 4 respectively; unused places are not invitations
- WHEN a full latest batch with at most four possible successes has an expired invitation
  revoked and later replaced
- THEN revocation excludes that row from N and frees one place; the verdict includes that
  capacity until replacement. Replacement enters the partition once; revoked rows remain in
  total-issued history. An older batch has C = 0 because S01 forbids new invitations there
- WHEN an unaccepted link reaches its 104-day hard cutoff with cleanup delayed
- THEN it is final Not accepted even if a stale status projection said pending

##### Scenario: Approval rolls back
- WHEN the approval transaction fails after stamping the window (audit insert rejected)
- THEN neither `approvedAt`, `publishWindowStartedAt` nor `firstBookableAt` is set, and the CLI
  exits 1

Frozen by: `packages/e2e/tests/invitations.e2e.ts` (the "Ask and deadline" and "Deadline passes"
cases, as extended by S02) and S01's unit tests for the invite page, the `/mentor` line and the
batch summary. These are S02's Frozen-by artifacts for this requirement, characterized in step 9
before the change.

S02's scenario "Acceptance races approval; latest invitation wins" is unchanged and stays in
force. `withMentorLock` is behaviour-preserving, and the same tests pin it.

## 📝 Requirement traceability

| Requirement | Steps | Oracle |
|---|---|---|
| #17 AC1 | 1–3 | Save at both inclusive edges of both durations; page shows both prices (e2e) |
| #17 AC2 | 2–3 | Field errors with the range for min − 1 / max + 1; nothing stored; bounds changed via `operator:settings` take effect at the next save (foundation's owed #17 consumer tests, including the old-bounds-read overlap) |
| #17 AC3 | 4–8 | Durations 25/50 only (zod + DB check); public list shows the duration |
| #17 AC4 | 5, 8; #20 | `isOfferable` boundary at exactly 2 h; page hides earlier slots. Booking-time refusal is #20 AC4, which must call `isOfferable` |
| Foundation Q5 notice and display | 2–3 | Out-of-bounds stored price shown on the page and flagged in the editor |
| S02 handoff: `isPublic`, unpublish effects | 3, 8 | Prepared-before-approval and unpublish/re-publish scenarios |
| D18 evidence, Q12 combination, threshold | 9–11 | Stamp hooks (5 writers), partition property test, verdict thresholds, e2e with back-dated rows |

## 📝 Edge Cases & Failure Scenarios

| Case | Behavior |
|---|---|
| Stored price outside narrowed bounds (foundation Q5) | Shown and listed; editor notice; the next save needs both prices inside. |
| Settings missing | `savePrices` fails closed; the owner editor shows the unavailable-settings state and keeps slot operations available. Public stored prices and slots are unaffected. |
| Profile unpublished, awaiting approval, or role revoked | Page 404 (S02); editor works for prepare (role revoked: the editor is 403 by guard, data is kept and deleted with the profile by S02 cleanup). |
| Role re-granted (E01 CLI) to a mentor whose public profile, prices and slot already exist | Bookable again immediately, but **no stamp** until their next price save, slot publish or profile save (RoleService is not hooked, S02 Q14). Only affects re-grants, not first-time invitees, whose role comes from acceptance. Accepted. |
| Slot passes the 2-hour mark | Disappears from the page at request time; no write. If it was the last one, the mentor is no longer bookable; the stamp stays (Q9). |
| Publish exactly at the boundary (now + 2 h) | Accepted, then instantly "Closed for booking". It still stamps if it completes the predicate at that instant: `isBookable` is evaluated with the same `now`. Acceptable: R14's boundary is inclusive. |
| DST: 2027-03-28 02:00–02:59 / 2027-10-31 02:00–02:59 Warsaw | Nonexistent / ambiguous, refused with their messages; slots spanning the change are fine (instants are UTC; durations are elapsed minutes). |
| Server or browser in another time zone | Conversion and display always pass `Europe/Warsaw` to `Intl`; tests run under `TZ=UTC` and `TZ=America/New_York` (launch separate test processes with each TZ set before Node starts; changing or injecting a formatter alone does not establish host-zone independence). |
| Node built without full ICU | `zonedLocalToInstant` would mis-resolve zones. Official Node builds ship full ICU; a unit test asserts a known Warsaw offset so a small-ICU runtime fails CI instead of production. |
| Two tabs publish overlapping slots | Serialized by `withMentorLock`; second gets `slot_overlap` (deterministic e2e with a held User lock, per the race-test lesson). |
| Mentor deletes a slot while a mentee views the page | The page is a snapshot; E03-S02 re-checks the slot under lock when booking. |
| Approval when prices exist but every slot is past | Not bookable; no stamp. The mentor's next offerable slot stamps (if before the deadline it counts in time). |
| Invitation anonymized (user deleted, #32) | `firstBookableAt` kept like `acceptedAt`; outcome stays computable; batch counts never change after the fact. |
| Re-invited mentor (role revoked, then a new invitation accepted in a later batch) while the earlier window is running | Only the latest accepted invitation is stamped. An unstamped earlier invitation stays Open until its deadline, then Not published (or Q12 miss if applicable), even if publication was inside its earlier window. Already stamped earlier invitations keep their success. Accepted by Q10: S01 refuses current mentors (`already_mentor`), so this requires a role revoke and re-invitation. Role revocation is separate audit history, not `invitation.revokedAt`: S01 forbids revoking accepted invitations. Unit-tested. |
| CLI-granted mentor with no invitation | Prices/slots work; nothing is stamped; not in any batch (S01 grilling Q6). |
| `withMentorLock` retries exhausted | `busy` field-less failure; nothing written; retry. |
| 40-slot cap reached with slots inside the 2-hour window | Those still count as open future slots until they start; the mentor waits or deletes one. |

## 📝 Risks & Impact Review

- **D18 meaning (product, accepted under Q9).**
  - A mentor can publish one slot and delete it a minute later, and still count as published.
    This was accepted because the stamp records a real bookable state, and the founders see the
    current slots on the mentor's page.
  - If E02-S04 later adds Connect to "bookable" (Q6), mentors stamped before that change will
    have been counted under the weaker rule. **S04 must not rewrite existing stamps.** It should
    either apply only to batches started after it ships, or record a superseding decision.
- **Two-hour lead vs. urgent help (A04, R14):** the product stays explicitly scheduled, and the
  copy makes no speed promise. This is unchanged and is measured by #27.
- **Warsaw-only time display (Q4):** a mentee abroad must convert times themselves. The label is
  always visible. Moving to viewer-local display later is additive, because instants are stored
  in UTC.
- **Hard to reverse:**
  - the `mentor_slot` shape, once E03 bookings reference slots;
  - the 15-minute grid check;
  - `first_bookable_at` semantics, once a batch has been read;
  - the `@devmentor/core/zoned-time` entry point (BC §1).

  Before E03, rollback is `migrate:down` per phase. After that, roll back code only.
- **Changes to merged-spec behavior (S01/S02):**
  - S02 `save` takes the invitation lock first;
  - S02 approval and S01 acceptance gain a stamp;
  - the batch summary replaces S02's overlapping counters;
  - the profile delete copy now includes prices and times;
  - S01's pre-batch note names E03-S02 as part of the gate and the approval start (Q15).

  All of this lands in this story's PR on top of the merged S01/S02 code, and each change is
  pinned by the Delta's frozen tests. No product decision of S01/S02 is reversed. The S02 counters
  were explicitly placeholders for "S03 owns the D18 threshold".
- **Repository rules:**
  - pure time and bookability rules sit in `app/src/domain` (client-safe), and the zone helper in
    `core` (framework-agnostic);
  - entities live in `db` and register in `entities/index.ts`;
  - public pages use Tailwind only, and `/backend` uses shadcn;
  - there are no new dependencies.

## 📝 Decisions in play

| Id | How this spec relies on it | Owner (approval) |
|---|---|---|
| R01 | 25 or 50 minutes, per slot (Q2) | product owner |
| R03 | "Text sessions" on the page's Sessions block | product owner |
| R08/D09 | Mentor sets both prices within bounds; no cross-duration rule (Q8) | product owner |
| R21/D28 | PLN; both prices required; bounds from versioned settings | founders as operator |
| R14/D22 | `isOfferable` ≥ 2 h, inclusive; no speed promise | product owner |
| R13/D21 | Slots give #19 its "most recent published availability" (`mentor_slot.created_at` of offerable slots) | product owner |
| R17/D18 + D31 | Stamp = published; window from approval; threshold 5 of non-revoked; advisory | product owner |

No brief decision is superseded. Q1–Q15 are design decisions approved by the product owner on
2026-12-01. Q15 tightens the S01 Q9 operational release gate; it changes no code rule.

## 📝 Migration & Backward Compatibility

The changes are additive:
- **BC §1:** the new entry point `@devmentor/core/zoned-time`.
- **BC §2:** the new route `/mentor/offer`. `/mentors/[profileId]` keeps its URL.
- **BC §3:** two new tables and one nullable column on `mentor_invitation`.

There are no env vars or scripts. The S02/S01 behavior changes are listed in Risks, and their
spec Deltas are MODIFIED above.

## 📋 Phasing

1. **Phase 1 – Prices** (after all dependencies): a mentor saves prices, and the page shows them.
2. **Phase 2 – Slots**: zoned time, slots, the two-hour filter, cleanup.
3. **Phase 3 – Bookable and D18**: stamp hooks, outcomes and verdict, docs, archive.

Phases are internal checkpoints in one implementation PR and one release (Q1); prices/slots
must not be used in production before all recorder hooks are active. No separate phase release
is permitted: it would lose first-publication evidence. Checkpoint service signatures are
extended to their final form in Phase 3; recorder injection/calls are added there, not replaced
with production no-ops. Every phase runs lint, typecheck, build, 100% unit
coverage and `test:integration` (UI and database changes).

## 📋 Implementation Plan

### Phase 1 – Prices
**Exit:** AC1/AC2 pass end-to-end. With prices and no slots, the page shows the prices and "No
open times right now".

0. Before any offer writer, extract `withMentorLock` from S02 `approve`, with retry and error
   mapping characterized on unchanged S02 behavior. Run S02 race tests unchanged. S02 `save`
   joins this wrapper in Phase 3. Phase 1/2 offer writers use it immediately; the recorder
   injection/calls are added in Phase 3 before any production use.

1. `db`: `MentorPricing` entity + checks, registered; migration `mentor-pricing` + snapshot. Unit
   metadata tests; on a throwaway database, run `migrate` → `migrate:down` → `migrate` and
   `db:schema:check`, recorded in the journal.
2. `app/src/server/mentor-offer/`: `offer-input.ts`, `offer-errors.ts`, and `MentorOfferService.getOwn`
   / `savePrices`; register `mentorOffer` (`.scoped()`) in `Cradle`. Unit tests use a fake EM,
   `fixedClock` and a fake `operatorSettings`, and cover:
   - inclusive edges ± PLN 1 for both durations, with both errors collected;
   - non-whole input, a missing profile, a lost role (no writes) and `settings_missing`;
   - the settings read happens after the lock, on the transactional EM;
   - the Q5 `outsideBounds` flags; missing settings leave flags unknown and omit fee/range hints.
3. `/mentor/offer` (prices section), the `/mentor` card, and the public page Sessions block
   (prices only). Add `savePricesAction`. Write `*.test.tsx` for each state (no profile, awaiting,
   notice, errors kept on failure). E2E `tests/mentor-offer.e2e.ts`:
   - a mentor saves 90/1,200 and the page shows them;
   - 601 is refused with the range;
   - in an isolated database, hold the existing pricing row with `pg` FOR UPDATE, submit a
     price save, and wait (bounded `pg_stat_activity`/`pg_locks`) for its upsert to block after
     the settings read. Commit narrower bounds via the settings CLI on another connection,
     release pricing in `finally`, and assert the old-bounds save succeeds. No test route or
     service import into the black-box e2e package;
   - in an isolated database (foundation e2e pattern), bounds narrowed through `operator:settings`
     leave the stored price shown with the notice;
   - `pageErrors()` is empty on every page.

### Phase 2 – Slots
**Exit:** #17 AC3 and the publication/filter part of AC4 pass. Slots are published, listed,
deleted and filtered at two hours. Booking-time refusal remains #20; this checkpoint does not
close that cross-story criterion or authorize production use.

4. `core/zoned-time.ts` + tests: a table of Warsaw conversions (winter, summer, both DST days with
   nonexistent and ambiguous times, invalid dates such as `2026-02-30`), a known-offset ICU guard,
   and stable results under at least two process `TZ` values. Add the `"./zoned-time"` export and
   BC §1.
5. `app/src/domain/session-timing.ts` + tests: `isOfferable` at exactly 2 h and 2 h − 1 ms,
   `slotEnd`, the pure `isBookable` truth table, and the limit constants.
6. `db`: `MentorSlot` entity + checks, migration `mentor-slot`, the same migrate round trip, and
   a direct INSERT off the grid or with duration 30 rejected (e2e step 8).
7. Service `publishSlot`/`deleteSlot`/`findPublicOffer`, plus the `auth:cleanup` rule (30 days,
   bounded, counts). Unit tests cover:
   - every validation message;
   - pure interval edges: touching is allowed, 1 ms of overlap is refused, containment,
     reverse containment, duplicate start and cross-midnight/DST elapsed endpoints;
   - service grid-valid overlap/non-overlap cases, including hidden prepared slots;
   - the cap at 40 and at 41;
   - the horizon on Warsaw dates today + 56 (allowed at any time) and today + 57, including across a
     DST change;
   - ownership (`not_found`), and deletion at startsAt − 1 ms versus exactly startsAt;
   - cleanup boundaries at 30 days ± 1 ms, the batch limit, and a repeat run.
8. UI: open-times form and list, public list, `/mentor` status lines. E2E:
   - publish 25 and 50, both listed with the right Warsaw times;
   - overlap refused;
   - with g = the first 15-minute grid instant ≥ now + 2 h 15 min, a slot inserted via `pg` at
     g is shown and one at g − 30 min is hidden. Arbitrary now-relative instants would violate
     the grid check, so the exact 2 h boundary is unit-tested with a fixed clock;
   - delete an own slot inside the two-hour window through the visible Delete control;
   - a deterministic concurrent publish: hold the mentor's User row lock in a `pg` transaction,
     start two grid-valid overlapping publishes, wait with a bounded deadline until both
     database sessions are blocked (`pg_stat_activity`/`pg_locks`), release, and assert one row
     and one `slot_overlap`. Always release the held lock in `finally`; merely starting two
     requests does not prove a race;
   - DB check violations;
   - `pageErrors()` is empty.

### Phase 3 – Bookable and D18
**Exit:** every Delta scenario passes, including the MODIFIED invitation requirement and its
frozen tests.

9. **Characterize:** in a commit on its own, make sure the Frozen-by artifacts
   (`tests/invitations.e2e.ts` "Ask and deadline"/"Deadline passes", and the unit tests for the
   invite page, the `/mentor` line and the batch summary) pin today's counters and copy. Run them
   green on unchanged code.
10. Use the wrapper extracted in step 0 (S02 race tests unchanged and green). Then:
    - run S02 `save` inside `withMentorLock`;
    - add the `invitation-first-bookable` migration (column + check);
    - add `MentorBookability` (`isBookable` SQL and `recordIfBookable`) and register it;
    - hook it into `savePrices`, `publishSlot`, S02 `save` and `approve`, and S01 `accept`.

    Unit tests cover each hook stamping once, no stamp without a window, never stamping an older
    invitation, sticky after deletes, rollback with the caller, flush before the SQL check, a
    stamp equal to the caller's `now` (approval/acceptance), and agreement of the SQL form with
    S02's `isPublic` and the pure `isBookable` on shared fixtures.
11. `d18-outcome.ts` + tests:
    - the outcome table at every boundary (D + 13/D + 14 UTC, W + 14 × 24 h ± 1 ms, a stamp at
      exactly the deadline counting as late);
    - a property test that the counts partition N;
    - the verdict at P = 5 and at P + U = 4/5; a not-accepted invitation that is undecided at
      `expiresAt − 1 ms` and final at `expiresAt`; the 104-day hard cutoff before cleanup;
      a reissue that turns Missed back into Open; C for empty/partial latest batches versus
      earlier batches, and revocation/replacement with partition totals preserved.

    Update `/backend/invitations` (badges, counts, verdict, the Q15 pre-batch note), and update
    the step-9 tests to the new scenarios. E2E in `tests/invitations.e2e.ts`:
    - accept → approve → prices → slot → stamp shown;
    - back-dated published-late, Q12-miss and verdict cases;
    - `pageErrors()` is empty.
12. Docs:
    - **AGENTS.md:** "slot timing rules live in `app/src/domain/session-timing.ts`; booking must
      use `isOfferable`", and "mentor writes take `withMentorLock` (invitation → User → profile)".
    - **BACKWARD_COMPATIBILITY.md:** §1, §2 and §3 entries.
    - **#20 spec handoff, recorded in the journal:** call `isOfferable` at booking, lock the slot,
      refuse deleting booked slots, exclude booked slots from the cleanup, and snapshot the price
      by the slot's duration. #20 is part of the batch-1 release gate (Q15); its release replaces
      "Booking opens soon" on the public page and in the Q5 notice.
13. **Archive the Delta:**
    - create `.ai/specs/capabilities/mentor-offer.md`;
    - apply the MODIFIED requirement to `.ai/specs/capabilities/mentor-invitations.md`;
    - move this spec to `.ai/specs/implemented/`;
    - set the implementation journal to done.
