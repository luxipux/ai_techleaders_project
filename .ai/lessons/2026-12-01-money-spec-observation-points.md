# Exact money and settings observation points

## Context
Reviewing domain foundation against E01 and payment consumers found numeric and concurrency
contracts that sounded precise but left implementers different observable behaviors.

## Finding
A safe integer grosze amount can lose a grosz when divided into a floating currency amount;
decimal percentage multiplication can create fractional basis points. An unlocked settings read
cannot guarantee ordering by the later write's commit. Relative test assertions and afterAll
restoration cannot isolate global settings changes from parallel suites.

## Lesson / How to apply
- Specify integer decimal parsing, exact intermediate arithmetic and quotient/remainder money
  formatting, including maximum-safe-amount and half-grosz oracles.
- Name the settings read as the observation point. Freeze displayed/charged monetary snapshots
  before Checkout and preserve them at confirmation; leave payment states to their owning spec.
- Bind audit and domain writes to the same transactional EM; recover only the intended unique
  constraint after rollback on a clean fork. Test real rollback, not just a mocked rejection.
- Give tests that mutate global settings their own migrated throwaway database.

Related: [spec](../specs/2026-12-01-domain-foundation.md),
[journal](../runs/2026-12-01-domain-foundation.md).
