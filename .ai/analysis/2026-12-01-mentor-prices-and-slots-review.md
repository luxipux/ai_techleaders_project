# Mentor prices and slots: cross-spec review

## Verdict

**Original: NO-GO / request changes. Revised: GO / approve for design.**
The findings below are corrected in the same commit. Implementation remains blocked on the
specified upstream implementations; this approval does not claim that booking exists or that
#17's booking-time criterion is complete.

## Evidence and scope

Reviewed `.ai/specs/2026-12-01-mentor-prices-and-slots.md` from `1f26d64` against merged E01
(PR #30), invitations S01 (#34), profile S02 (#35), and domain foundation (#36). Their local
files match merge commit `0ad8cfb42792a52c44e36e7b4f0b08aa8c4c1c7a` without differences.
Read product-brief.md, D31's S02 contract, backlog.md, compatibility policy, applicable lessons,
and live issue bodies [#17](https://github.com/luxipux/ai_techleaders_project/issues/17),
[#18](https://github.com/luxipux/ai_techleaders_project/issues/18),
[#20](https://github.com/luxipux/ai_techleaders_project/issues/20). An independent read-only agent
reviewed contracts and the revised text. This is a design review; no application code changed.

## Findings by severity

Line references below identify the **original** reviewed file, before corrections.

### Blocker

None found in the design contracts. All configured validation commands passed.

### Major — corrected

1. **D18 premature failure** (`spec:338–342`): an empty/latest batch or four pending invitations
   produces Missed while it can still acquire successes. Added remaining capacity C = 20 − N
   for the latest batch only; Missed requires P + U + C < 5. C stays outside the outcome
   partition/denominator. Earlier batches have no creation capacity. Added empty/partial,
   closed-batch, revoke/replacement, reissue and hard-cutoff scenarios; aggregate reads use
   one snapshot. Operator actions can revise an advisory verdict.
2. **Impossible overlap oracle** (`spec:538–540`): a successful 18:50 start violates the
   15-minute grid. Changed success to 19:00; 18:50 is rejected. Half-open touching remains
   a pure interval test. Added containment, duplicate-start, hidden prepared slots and DST
   endpoint cases. The existing overlap formula and User serialization are sound.
3. **Time/DST criteria lack stable observation points** (`spec:543–551`, `spec:432`): fixed
   December/2027 dates depend on the real clock/horizon, while a repeated-hour end can be
   ambiguous even when the start is valid. Added fixed clocks, explicit elapsed durations,
   Warsaw calendar horizon and endpoint offsets/dates for transitions or ambiguous endpoints.
   Verified the five new display oracles and both 25-minute ranges with Node Intl.
4. **Future-slot deletion contradicts UI** (`spec:279–281`, `spec:462`): the service and Delta
   allow future-slot deletion, but the editor removes Delete inside the two-hour window.
   Keep Delete until startsAt, with locked server revalidation and exact-boundary tests.
5. **Missing-settings page guarantee is undefined** (`spec:245–249`, `spec:691`): getOwn calls
   current(), which throws, yet the editor supposedly survives. Define unavailable settings,
   omit unknown bounds/fee/notices and disable price saves; preserve stored-price/slot display
   and slot operations. Public stored-price reads remain independent of settings.
6. **Implementation ordering and split releases lose evidence** (`spec:774–777`, `spec:789`,
   `spec:845`): offer writers require a lock extracted only in Phase 3, and separate releases
   can expose bookable offers before stamps exist. Extract the wrapper at step 0; phases are
   internal checkpoints in one release, with all five hooks active before production use.
7. **First-moment guarantee overstates accepted re-grant behavior** (`spec:588–591`,
   `spec:693`): no role hook exists, so the recorded instant can be a later content write.
   Qualify the recorder and TLDR as first observed by supported writes, never backdated.
   Preserve the accepted exception and Q10 latest-invitation-only policy.
8. **Settings-overlap test lacks an executable plan** (`spec:650`, `spec:796–798`): the spec
   claims foundation's owed old-bounds-read test but only specifies narrowing before save.
   Specify a held pricing-row lock, verify the save's upsert is blocked after its settings
   read, change settings independently, then resume. This preserves black-box e2e boundaries
   without a production test route. Concurrent slot tests also verify blocked sessions.

### Minor — corrected

- **Scope/criterion claims** (`spec:808`): “AC3/AC4 pass” overclaims booking-time refusal.
  Mark #17's timing/filter contribution separately from #20's booking enforcement. Keep
  Stripe/Connect, reservations, snapshots and booked-slot safeguards as #18/#20 handoffs.
- **Q10 history wording** (`spec:703`): accepted invitations cannot carry revokedAt. Role
  revocation is separate history; unstamped older rows remain Open until their deadline,
  while previously stamped rows preserve success.
- **Placement/registration wording** (`spec:199`, `spec:431`): describe both new scoped
  registrations and distinguish frontend Tailwind pages from the shadcn backend readout.

## Validation gate

| Command | Environment | Result |
|---|---|---|
| npm run lint | sandbox default | PASS |
| npm run lint | NODE_ENV=test | PASS |
| npm run typecheck | sandbox default | PASS |
| npm run typecheck | NODE_ENV=test | PASS |
| npm run test:coverage | sandbox default | PASS — 154 tests, 100% all metrics |
| npm run test:coverage | NODE_ENV=test | PASS — 154 tests, 100% all metrics |
| npm run build | sandbox default | PASS — production build |
| npm run build | NODE_ENV=test | PASS — script pins production |
| git diff --check | final document edits | PASS |

Integration tests were not run: this commit changes documents only, with no runtime, route,
UI or database changes. The spec requires them in each implementation checkpoint; newly
specified scenarios are future implementation obligations, not tests executed in this review.
Commands ran in /workspace outside the bubblewrap wrapper after repeated pre-execution
`Failed RTM_NEWADDR` errors; approved execution completed successfully.

## Contract consequences

No active brief decision or merged-spec contract is superseded. Q12's UTC acceptance-date
cutoff remains distinct from the mentor's elapsed W + 14 × 24-hour deadline; Q12 wins once,
and a stamp exactly at the deadline is late. Sticky timestamps survive profile deletion and
invitation anonymization. Stored prices survive narrower bounds. The 56-day horizon follows
the original journal's Warsaw-calendar decision. No new dependency or payment behavior is added.

## Lessons check

- 2026-12-01-retention-preserves-invitation-history — not repeated; C is outside N, revoked
  rows remain history, and replacements count once.
- 2026-12-01-deadline-clock-needs-live-capability — repeated in original split-release allowance;
  corrected to one release before production use.
- 2026-12-01-erasure-not-gated-on-revocable-role — not repeated; S02 owner profile erasure
  still cascades prices/slots after role loss.
- 2026-12-01-profile-review-concurrency-and-retention — not repeated; Q12 takes precedence,
  latest-record selection/revalidation and retention evidence remain intact.
- 2026-12-01-append-only-and-race-specs — race proof incomplete originally; now wait for blocked
  sessions. No new append-only table; domain-specific errors already use AppError subclasses.
- 2026-12-01-money-spec-observation-points — test plan incomplete originally; held-upsert
  scenario now specifies the old-bounds observation and isolated settings database.
- 2026-12-01-money-moving-operator-changes — not repeated; operator change rules remain foundation's.
- 2026-12-01-stamp-in-writer-transaction — not repeated; same tx, flush before SQL, one now,
  retry-owning wrapper and grid-valid fixtures remain required.
- 2026-11-24-next-build-requires-production-node-env and 2026-11-25-ci-tests-run-with-node-env-test
  — not repeated; both environments passed and builds pin production.
