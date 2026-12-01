# Fence remote observations with a transactional revision, not a timestamp

## Context
A second review of payments foundation disproved the earlier pre-fetch syncedAt guard.

## Finding
An app can read an early timestamp and pause before fetching. A competitor can read a later
timestamp, fetch an older Stripe state, then apply it after the first app fetches newer state.
Ordering fetch starts or completions does not order remote observations. A stale-success ack
also discards the only event that could repair state. A lifecycle no-op is not an external-write receipt.

## Lesson / How to apply
Read a committed reconciliation revision before HTTP and compare/advance it in the same
transaction as effects. On conflict discard the snapshot, roll back and re-fetch/retry; never
mark it processed. Increment even for unchanged reconciliations. Test delayed HTTP starts and
reversed completions with barriers. Keep HTTP outside transactions. For money writes, persist
an operation intent and unique occurrence key so work resumes after commit/crash; a subject’s
unchanged state cannot prove whether the remote write happened. Restore SET LOCAL on success,
but roll back before more SQL after a PostgreSQL statement error. Log allowlisted fields only,
not stack lines that may contain multiline messages.

Related: [spec](../specs/2026-12-01-payments-foundation.md),
[review](../analysis/pre-implement-2026-12-01-payments-foundation.md).
