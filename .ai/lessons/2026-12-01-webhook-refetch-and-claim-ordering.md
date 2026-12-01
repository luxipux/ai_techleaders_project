# Webhook re-fetch does not order events; claim rows must satisfy CHECKs per statement

## Context
Fresh-context review of the payments-foundation spec (lifecycle helper + Stripe webhook idempotency).

## Finding
- "Re-fetch the object on every event" makes one event independent of its payload, but two
  different events for the same object can still apply their fetches in the wrong order when the
  reverse transition is legal (`ready ↔ restricted`).
- PostgreSQL checks CHECK constraints at the end of each statement, and they cannot be deferred. A
  claim INSERT that sets `status = processed` while a later UPDATE fills `processed_at` fails a
  `processed_at iff status` CHECK on every first delivery.
- A live Stripe Connect endpoint also receives test-mode events from connected accounts. Rejecting
  a mode mismatch with 400 makes that endpoint fail for days.
- `SET LOCAL` leaks into the caller's transaction, and exception messages may echo PII into logs.

## Lesson / How to apply
- Correction from the second review: a pre-fetch database timestamp does not order remote
  observations. Use a transactional revision fence and retry/refetch on conflict; see
  [observation fences](2026-12-01-webhook-observation-fences.md). Never acknowledge a discarded
  stale snapshot as processed.
- Write every column that related CHECKs constrain in the **same** statement. Add a unit assertion
  on that SQL.
- On Connect endpoints, acknowledge other-mode events with 200 and store nothing. Reject them only
  on the platform endpoint.
- Restore SET LOCAL lock timeouts on success; after a PostgreSQL statement error roll back
  before more SQL. Log fixed categories and allowlisted codes only, no raw name/message/stack.
- Audit operator retries on a separate fork, so a failed attempt is still recorded.

Related: [payments-foundation spec](../specs/2026-12-01-payments-foundation.md), [run](../runs/2026-12-01-payments-foundation.md)
