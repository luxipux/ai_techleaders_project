# Lessons Learned

Long-term memory for LLM agents (and humans) working on this repo. **Read this file at the start of every task.**

## When to add a lesson

- After fixing a bug (root cause + how to avoid it).
- After discovering a non-obvious constraint, convention, or pitfall.
- After a correction from the user that should apply to future work.

## How to add a lesson

1. Create `.ai/lessons/YYYY-MM-DD-slug.md` (format: see [lessons/README.md](lessons/README.md)).
2. Add a one-line entry to the index below (newest last).
3. Do this in the same commit as the fix, and mention it in the run journal entry.

Don't duplicate: if a lesson already exists, update it instead.

## Index

<!-- Format: - [YYYY-MM-DD-slug](lessons/YYYY-MM-DD-slug.md) — one-line summary -->

- [2026-11-24-next-build-requires-production-node-env](lessons/2026-11-24-next-build-requires-production-node-env.md) — sandbox exports NODE_ENV=development; app build/start scripts must pin NODE_ENV=production
- [2026-11-24-next-env-cjs-esm-interop](lessons/2026-11-24-next-env-cjs-esm-interop.md) — `@next/env`: named import in next.config.ts, default import in ESM scripts/CLI configs
- [2026-11-24-mikro-orm-snapshot-name](lessons/2026-11-24-mikro-orm-snapshot-name.md) — pin `snapshotName`; default embeds the DB name and differs per developer
- [2026-11-24-shadcn-cn-package](lessons/2026-11-24-shadcn-cn-package.md) — shadcn components import `cn` from shadcn's `cn` package; keep it, re-export via `@devmentor/ui/lib/utils`
- [2026-11-24-next-title-template-scope](lessons/2026-11-24-next-title-template-scope.md) — a layout's `title.template` skips the page in its own segment; use `title.absolute` there
- [2026-11-25-skills-untracked-on-main](lessons/2026-11-25-skills-untracked-on-main.md) — skills now live on main (`.claude/skills/*` symlinks to `.agents/skills/*`, ESLint-ignored); never restore them by copying
- [2026-11-25-ci-tests-run-with-node-env-test](lessons/2026-11-25-ci-tests-run-with-node-env-test.md) — CI runs unit tests with NODE_ENV=test (sandbox: development); @next/env skips .env.local then, so pin NODE_ENV in such tests and check `env -u NODE_ENV`
- [2026-11-27-product-owner-approves-decisions](lessons/2026-11-27-product-owner-approves-decisions.md) — the user is the product owner and approves decisions; brief owner columns name source authors, not approvers
- [2026-12-01-retention-preserves-invitation-history](lessons/2026-12-01-retention-preserves-invitation-history.md) — anonymize invitation records without changing batch history or capacity; reissue never resets the original PII cutoff
- [2026-12-01-deadline-clock-needs-live-capability](lessons/2026-12-01-deadline-clock-needs-live-capability.md) — a feature that starts a deadline clock needs the measured capability live first; write a release gate into the spec
- [2026-12-01-erasure-not-gated-on-revocable-role](lessons/2026-12-01-erasure-not-gated-on-revocable-role.md) — let owners delete their own published data with `account.self`, not the revocable role that let them publish; `updatedAt` clocks give no grace from a revoke

- [2026-12-01-profile-review-concurrency-and-retention](lessons/2026-12-01-profile-review-concurrency-and-retention.md) — approval fingerprints, latest-record revalidation, retention episodes and separate deadline/outcome evidence
- [2026-12-01-append-only-and-race-specs](lessons/2026-12-01-append-only-and-race-specs.md) — append-only needs a TRUNCATE trigger too; make race tests deterministic with a held pg transaction; domain error codes need AppError subclasses
- [2026-12-01-money-spec-observation-points](lessons/2026-12-01-money-spec-observation-points.md) — exact integer money contracts, settings-read observation points, shared transactional EM and isolated settings tests
- [2026-12-01-money-moving-operator-changes](lessons/2026-12-01-money-moving-operator-changes.md) — operator changes that end up in immutable snapshots need a preview/confirm step, a notice rule and a remediation path; money precision is a product decision
- [2026-12-01-stamp-in-writer-transaction](lessons/2026-12-01-stamp-in-writer-transaction.md) — flush before raw checks, one `now` per operation, lock wrappers own the transaction, grid-valid e2e fixtures, bounded "undecided" in verdicts
- [2026-12-01-capacity-and-time-spec-oracles](lessons/2026-12-01-capacity-and-time-spec-oracles.md) — count unissued capacity outside outcome totals, intersect acceptance constraints, pin clocks and label ambiguous endpoints
- [2026-12-01-release-gate-matches-measured-predicate](lessons/2026-12-01-release-gate-matches-measured-predicate.md) — a measured window's release gate must include every story that makes its predicate literally true for users (D18 needs booking live)
- [2026-12-01-webhook-refetch-and-claim-ordering](lessons/2026-12-01-webhook-refetch-and-claim-ordering.md) — re-fetch needs a transactional revision fence (corrected on second review); claim CHECKs, Connect other-mode acks, rollback-aware timeouts and allowlisted logs

- [2026-12-01-webhook-observation-fences](lessons/2026-12-01-webhook-observation-fences.md) — fence observations with a transactional revision and refetch on conflict; lifecycle no-ops cannot prove remote writes
- [2026-12-01-review-fixes-hide-product-choices](lessons/2026-12-01-review-fixes-hide-product-choices.md) — surface review fixes that change runbooks, delays, retention or forever-table shape to the product owner; sum every timeout and lock wait into a stated budget
- [2026-12-01-lifecycle-write-order-vs-checks](lessons/2026-12-01-lifecycle-write-order-vs-checks.md) — write columns the old state forbids after a transition and columns the new state requires before it; freeze inputs once an external create may have run
- [2026-12-01-connect-reset-and-readiness](lessons/2026-12-01-connect-reset-and-readiness.md) — fence reset eligibility and deletion phases, preserve early-webhook state, serialize D18 writes and use fixed backfill cutoffs
- [2026-12-01-verify-vendor-facts-behind-decisions](lessons/2026-12-01-verify-vendor-facts-behind-decisions.md) — link the vendor doc behind any decision rationale; unverifiable vendor facts become pre-live gates; irreversible vendor parameters get a test-mode smoke gate
