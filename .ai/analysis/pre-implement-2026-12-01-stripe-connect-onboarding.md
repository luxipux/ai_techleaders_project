# Stripe Connect onboarding: cross-spec review

Original verdict: **no-go**. The High findings below fail the correctness/readiness gate.
Revised verdict: **go for implementation after declared prerequisites and phase gates**.
This is a reviewed design, not evidence that Stripe integration or payout execution exists.

Reviewed 2026-12-01 against merged E01, S01–S03, domain-foundation and payments-foundation,
product-brief.md, backlog.md, BACKWARD_COMPATIBILITY.md, CODE_REVIEW.md and relevant lessons.
GitHub #18/#28/#22 bodies/comments and #20 body were read; no tracker writes. Baseline acb78a7.
Main was inspected: only HealthService, the health route and an empty entity registry exist;
the merged feature specifications are designs, not implemented dependencies.

## Findings by severity (all applied)

| ID | Severity | Evidence in original spec | Failure and applied fix |
|---|---|---|---|
| H1 | High | ensureStripeAccount; Q5; Step 1 | Non-PL recipient agreements contradict Stripe’s cross-border Connect flow. Use full for all 31 policy countries; distinguish country policy from platform eligibility/pricing and require pinned SDK/API test-mode smoke plus country validation. |
| H2 | High | reset and reset/refresh edge case | Ever-ready check precedes external deletion, so refresh can become ready meanwhile; in-flight create can also be orphaned. Persist reset intent before HTTP, refuse unresolved creation, fence eligibility, persist delete authorization, and commit eligibility refusal evidence before returning. Concurrent runners cannot cancel after DELETE may have started. |
| H3 | High | ensureStripeAccount completion and webhook-before-commit edge | Early webhook can reach pending/ready; account_created is unchanged only at onboarding, so later completion throws. Re-read identity/state, attach only from not_created, skip the transition for an already-linked identical account; initial readiness uses fenced retrieve. |
| H4 | High | targetStatus rules 5–7; pending UI | Currently due requirements without a disabled reason incorrectly become pending with no Continue control. Add actionable due items before pending; retain ready when still payable. Ever-ready input prevents ready→restricted→pending regression. |
| H5 | High | applySnapshot missing-account no-op | Missing active ready accounts retain ready indefinitely. Use an explicit account/missing union, turn active missing into restricted/non-ready with founder recovery, and keep benign no-effects limited to reset/closed. Auth/permission failures remain failures. |
| H6 | High | Bookability amendment: webhooks lock only connect_account | A rejection can commit between the stamp writer’s predicate read and stamp commit. Serialize remote apply on User before account, without nesting S03’s transaction-owning wrapper inside reconcile; preserve invitation→User ordering and pin both commit orders with held DB transactions. |
| M1 | Medium | Bookability amendment and approval Delta | Full isBookable on public offer display hides stored prices when there are no slots; approval oracle omits payoutBlocked. Share only the blocked subpredicate for visibility, require full bookability for list/booking, add blocked approval/window and unblocking/rollback tests. |
| M2 | Medium | refresh CLI/API; Testing; Phase 3 backfill | A 500-row cap cannot prove full backfill, and current mode is undefined when unconfigured. Add fixed --before cutoff and updated_at progress, selected/remaining/unresolved counts, no-id intent recovery, multi-pass >500-row test; unconfigured list explicitly includes both modes. |
| M3 | Medium | Routes; service scope; foundation contracts 5–7 | Added User lock exceeds the inherited three-wait budget; refresh/readiness transaction composition is unclear; actual payout hold is untestable in onboarding. Share an absolute deadline, use transactional scope, map lock/busy errors, and explicitly hand #18 AC2 execution proof to #22. |
| M4 | Medium | Adoption after 23 h; Delta verifying; snapshot type/allowlist | A negative capped scan cannot safely authorize another create after key expiry; deleted is undeclared; wildcard rejected.* is not a SQL allowlist; verifying criterion lacks due/ever-ready preconditions. Stop creation after 23 h without adoption, add union/exact stored codes, and align scenario preconditions with mapping. |
| L1 | Low | Prior-spec references/backlog and Risks | Blanket payout-free foundation wording contradicts approved Q12; release-order wording overclaims “before S03 ships”. Annotate the narrow Q12/onboarding-call exceptions, preserve all other D18 rules, and state the existing #20→#18→batch-1 dependency without requiring mentor onboarding. |

## Readiness and backward compatibility

Scope is limited to onboarding account/link/delete operations and the approved Q12 predicate
amendment. Money, fee versions, pre-Checkout snapshots, booking/payment/payout dispatchers,
transfers, refunds and financial compensation remain #20/#22. No product-brief non-goal is added.
D18 stamps, approval-window clocks, invitation selection, outcome partition, unused capacity,
threshold five and batch-1 gate remain unchanged. No new invitation cohort version is needed:
#20 already depends on #18 and all referenced features remain unimplemented.

All six BC surfaces were checked across all three phases. Package/Cradle additions are scoped;
new DB table/checks/migration/snapshot are additive; routes/CLI/test env additions retain existing
contracts; sandbox, ORM config, existing exports/scripts and health response are untouched.
The pure payoutBlocked parameter has an optional false compatibility default for one release,
while production consumers are all updated explicitly. No applied migrations are edited.

Phase exits now name unit/DB/browser/CLI oracles and actual Stripe parameter validation.
The foundation and S01–S03 implementation prerequisites still block starting implementation.
#28’s real test-mode account create/read must be demonstrated during Phase 1; a fake does not
prove Stripe eligibility. Live release retains #20’s live-key, hosting, legal and payment gates.
No claim is made that #18 AC2’s actual payout-held criterion is complete here.

## Verification and audit limits

Independent read-only agents reviewed mapping/races and bookability/scope; second review caught
concurrent reset cancellation, fixed with a durable delete phase, and the capped-backfill oracle.
The reset’s fetched payable refusal preserves rejected when verify is illegal, while persisting
ever-ready evidence. Remote retrieve-and-delete is not atomic; Stripe balance/deletion refusals
remain explicit recovery cases, and no financial remediation is performed by this feature.

Official Stripe cross-border payout, service-agreement and Account object pages were read on
2026-12-01. Cross-border guidance explicitly excludes recipient agreements and permits separate
charges/transfers without on_behalf_of. The SDK is not installed by this foundation yet, so actual
pinned-version/platform validation remains a mandatory Phase 1 gate. No real Stripe request,
account creation or deletion was performed during review.

Documentation-only changes. npm run lint, npm run typecheck, npm run test:coverage (154 tests;
100% statements/branches/functions/lines) and npm run build passed. Integration/browser tests
were not run: no route/UI/DB implementation changed, and the new oracles require the future
prerequisite implementations. git diff --check passed. Existing .claude/settings.json edits
are unrelated and excluded from the commit. No push.
