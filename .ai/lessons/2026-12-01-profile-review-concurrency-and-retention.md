# Review approval snapshots, lifecycle episodes and outcome evidence separately

## Context
Reviewing E02-S02 against S01, D31, backlog.md and #16 exposed unsafe approval tokens,
missed acceptance/role-change races and retention promises stronger than their implementation.

## Lesson / How to apply
- Use a fingerprint of canonical reviewable content (or a monotonic revision), not a timestamp,
  for approval. Equal-clock edits must not authorize unseen content.
- Select the latest lifecycle record before filtering its state; after acquiring coordinating
  locks, revalidate the candidate and roll back/retry rather than reversing lock order.
- A cleanup-observed role-loss stamp must reconcile a later revoke, including re-grant/revoke
  between runs. Under a User lock, recheck permissions before clearing retention metadata.
- Bound both observation and deletion delays: daily stamping plus strict >90-day deletion can
  take up to 92 days from revoke. Audit expiry starts at event creation, not subject deletion.
- An elapsed deadline is time evidence, not publication-failure evidence. Preserve historical
  denominators and keep overlapping counters separate until the outcome-owning story defines them.
- Linkable ids/dates remain personal data. Name residual-audit and backup-restore erasure release
  evidence rather than claiming anonymous history or complete erasure from a row deletion.

Related: [review report](../analysis/pre-implement-2026-12-01-mentor-profile.md),
[spec](../specs/2026-12-01-mentor-profile.md), [journal](../runs/2026-12-01-mentor-profile.md).
