# Self-service erasure must not depend on a role that can be revoked

## Context
Self-review of the E02-S02 mentor-profile spec. Every profile action, delete included, required
`mentor.workspace`. After an operator revoked `mentor`, the owner could still see their hidden
profile but could not delete it, so their personal data waited up to 90 days for cleanup.

## Rule
- When users publish personal data under a role, gate *creating/publishing* on that role but gate
  *unpublish/delete of their own data* on plain ownership (`account.self` keyed by
  `actor.userId`). Give the owner a reachable place to do it after losing the role.
- A retention clock based on `updatedAt` bounds retention after role loss only because the former
  owner can no longer edit. It does not give a grace period from the revoke; don't claim one.
- State retention boundaries with one operator ("more than N days") and pin the N-day case in tests.

Source: [mentor profile spec](../specs/2026-12-01-mentor-profile.md), self-review findings H1/H2.

Update (2026-12-01): the product owner wanted retention counted from revocation. Without changing
E01's `RoleService`, a daily cleanup pass stamps the role-loss time (`mentorRoleLostAt`), clears it
on re-grant and deletes 90 days after the stamp. Default to this pattern when a grace period must
run from a role change.

Review correction (2026-12-01): reconcile the observed stamp with a later mentor revocation
audit event, including re-grant/revoke between cleanup runs. Recheck mentor under User lock
before save can clear the stamp. Daily observation plus strict >90-day deletion can take up
to 92 days from revoke, not the earlier 90–91 estimate. See
[review lesson](2026-12-01-profile-review-concurrency-and-retention.md).
