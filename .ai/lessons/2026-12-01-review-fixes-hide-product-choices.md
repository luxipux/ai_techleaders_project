# Review fixes can hide product choices; budget timeouts with numbers

**Context:** payments-foundation, second review (Codex, 970d0c6) and the grilling that followed.

**What happened:** The review stated that it asserted "no new product approval", yet several fixes
were product choices. Forbidding manual SQL after 30 days changed the founders' runbook. A
global fence trades visible failures and delays for simplicity. Demoting history timestamps left
dispute ordering unsolved in a forever, append-only table that cannot be backfilled later. The
time budget was "measure before release" with no numbers, and its worst case (~26 s) was
unbounded against an undocumented Stripe timeout.

**Rule:**
- After a technical review, list each fix that changes operator workflow, user-visible delay or
  error copy, retention/audit scope, or the shape of a forever table. Put those to the product
  owner before marking the spec ready.
- Forever, append-only tables get every ordering/identity column they will need on day one.
- Any synchronous external endpoint gets an explicit worst-case budget that sums network
  timeouts, retries and every lock wait. State what happens when the caller gives up first.
