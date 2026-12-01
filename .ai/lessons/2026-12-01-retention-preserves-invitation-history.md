# Retention must preserve invitation history and capacity

## Context
The E02-S01 spec originally deleted expired invitation rows while deriving batch counts and
capacity from surviving rows. Cleanup could turn 20 invited / five accepted into five invited /
five accepted and reopen capacity in the same batch. Reissue could also postpone PII erasure.

## Rule
- When cleanup affects records used for historical measurements or quotas, preserve anonymized
  records or durable counters and test counts before and after cleanup.
- For mentor invitations, only explicit revocation frees capacity; expiry and anonymization do not.
- Compute the unaccepted invitation PII cutoff from immutable original creation time. Reissue
  must not reset that time, and link expiry must not exceed the cutoff.
- Specify database tests for cleanup, revocation, reissue and the full-batch regression together.

Source: [mentor invitations spec](../specs/2026-12-01-mentor-invitations.md), product-owner
retention decisions on 2026-12-01.
