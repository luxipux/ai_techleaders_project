# Evidence stamps written inside the writer's transaction

- **Context:** E02-S03 spec review (D18 "first bookable" stamp written by price, slot, approval and acceptance writes).
- **Rule:**
  - When a write may complete a condition that a SQL check then reads, call `flush()` on the transactional EM before the raw query. MikroORM does not auto-flush before `execute`.
  - Read `clock.now()` once per operation, after the locks, and pass it to every time check and stamp. Otherwise a boundary check can go stale while the operation waits for a lock, and stamps that should be equal will differ.
  - A lock helper that retries "the whole transaction" must own that transaction, as a wrapper with a callback. A helper called inside the caller's transaction cannot restart it.
  - E2E fixtures must satisfy the database checks: put time fixtures on the slot grid, and leave exact-boundary cases to unit tests with a fixed clock.
  - An advisory verdict that treats long-lived rows as "undecided" may never resolve. Bound "undecided" to the period in which the outcome can still really change.
