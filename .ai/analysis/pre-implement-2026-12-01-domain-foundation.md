# Domain foundation review — 2026-12-01

**Initial verdict: no-go. Revised verdict: go for Phase 1; Phase 2 remains blocked on E01.**
The original draft had ambiguous monetary/transaction contracts and contradictory acceptance
criteria. The requested corrections are applied; no product decision or payment implementation
was added. Technical readiness does not claim that E01 prerequisites exist or that implementation
tests have passed.

Spec: [domain foundation](../specs/2026-12-01-domain-foundation.md).
Reviewed against the full [E01 spec](../specs/2026-11-27-accounts-and-access.md), including Q6a,
[backlog](../specs/backlog.md), product brief R08/R10/R18/R21, root/app AGENTS,
CODE_REVIEW.md and BACKWARD_COMPATIBILITY.md. Read GitHub bodies and comments for
[#17](https://github.com/luxipux/ai_techleaders_project/issues/17),
[#20](https://github.com/luxipux/ai_techleaders_project/issues/20),
[#22](https://github.com/luxipux/ai_techleaders_project/issues/22) and
[#25](https://github.com/luxipux/ai_techleaders_project/issues/25); no tracker mutations.
An independent read-only agent reviewed money, schema and transactions.

## Findings by severity (all corrected)

| ID | Severity | Evidence and consequence | Applied fix / implementation oracle |
|---|---|---|---|
| F01 | Critical readiness gate | Header was `draft`; the review skill's R1 forbids starting implementation from a draft. | Header now declares technical readiness against the already recorded Q1–Q6 decisions, with Phase 2's dependency gate preserved. No new product approval asserted. |
| F02 | High | Money accepts every safe integer, but decimal number formatting can lose a grosz: `MAX_SAFE_INTEGER / 100` formats as `.90`, exact amount `.91`. Fee input conversion is also ambiguous: `Number("0.07") * 100` is `7.000000000000001`. | Exact integer quotient/remainder formatting, ASCII whole/fraction parsing to bp, bigint arithmetic intermediates with safe-result conversion. Explicit rounding and maximum-safe-amount tests in steps 1/5. |
| F03 | High | Service step 6 injects an audit log without explicitly binding it to the transactional EM; arbitrary 23505 mapping can mask an audit error, and reading `currentVersion` in an aborted transaction fails. | Settings and audit share the callback EM; map only the named settings PK conflict after rollback, read with a clean fork. Step 4 tests propagation; step 6 forces an audit insert failure and checks both writes rolled back. |
| F04 | High | Consumer contract says snapshot “at creation” without defining the boundary relative to Checkout/confirmation. #20 confirms only after successful payment; #22 must preserve earlier fees. An implementation could reprice at the webhook. | Persist the immutable monetary snapshot before Checkout, use it for the displayed/charged total and payout, preserve it through confirmation/retries. #20 owns state/expiry/fresh-attempt semantics and its integration test; no lifecycle code here. |
| F05 | High | Structural Money inputs, reversed ranges, splitFee's bp domain and overflow behavior were underspecified, despite promises of PLN-only nonnegative exact money. | Runtime guards on helper inputs, exact arithmetic, safe outputs, reversed-range error and split bp 0–10,000; operator cap separately 9,999. Step 1 adds boundary/invalid-input oracles. |
| F06 | Medium | E01 Q6a still owes four primitives before #17, while Q1 moves two before #18/#20. Calling the earlier text “historical” leaves the live dependency contradictory. “No new dependencies” also conflicts with adding tsx early. | Update E01's live follow-up and backlog prerequisite notes; preserve original Q6a history. State runtime tsx/env-loader prerequisites and production-install verification. |
| F07 | Medium | Traceability credits #25 AC3 via a CLI audit, though AC3 retains a shared note for manual actions. #17 slot/timing, #20 payment/ownership and #22 held payout/forfeiture are omitted from the ownership map. | Mark manual-note criterion undelivered here, and map every affected issue criterion to the owning consumer. Distinguish pure fee splitting from actual transfers and forfeiture lifecycle. |
| F08 | Medium | Edge table promises new bounds if the change commits first, but a save can read old bounds, change commits, then save commits. No lock exists. Request-wide reuse can also carry stale display settings into a write. | Define operation settings-read observation point, bypass stale ORM results; overlap is accepted under Q5. #17 owes deterministic pause-after-read coverage. |
| F09 | Medium | Service “mirrored DB checks” accepts 1–500 trimmed/control-free characters, while DB permits spaces/control characters. History limits, patch/version shapes and actor validity lack errors; CLI show expects metadata absent from current(). | Code-point length and explicit SQL normalization/control checks, coherent user/CLI labels, int-version cap, patch/actor/limit errors. Full E01 user Actor and hasPermission reused; history protects identifiers/reasons and supplies CLI show metadata. |
| F10 | Medium | A settings suite mutates the shared E2E database; relative assertions/restoring in afterAll do not prevent parallel browser tests observing changed fees/bounds. Fresh-database Delta also cannot assume current version 1 on that shared database. | Own migrated throwaway database for the CLI suite, fresh seed oracle, bounded lock/child cleanup and teardown. Direct race insertion is explicitly a privileged fixture. |
| F13 | Medium | CLI promises before/after output, but change() originally returns only the new settings. Tax “out of scope for 1.0” conflicts with its paid-launch gate; the bounds-change success lacks a concrete Delta oracle. | Return the committed numeric diff/fromVersion in a discriminated change result, render without racy reads; add a bounds-change scenario; keep legal/tax settlement explicitly before paid launch, outside this foundation. |
| F11 | Low | “Any database client” rejects all modifications is untestable against owners/superusers disabling triggers. | Limit append-only criterion to normal DML with enabled triggers; retain privileged erasure/rollback migration exception. |
| F12 | Low | “Database down … nothing written” is false for a lost commit acknowledgement; effectiveFrom is not commit time. | Generic failure without rollback promise; show/history before retry; label timestamp informational and use version ordering. |

High findings are blocking correctness gaps in the initial R4 contract/readiness review. The
severity labels above describe the original defects; the revised spec has no unresolved blocker
within its declared scope.

## Readiness and scope

- R1–R6 pass for the revised plan: ready status; no blocking scope questions; explicit local and
  consumer test oracles; CLI/service/data contracts defined; phased dependencies and exit gates;
  existing surfaces verified in code. No UI is implemented by this spec, so UI design gates do
  not apply. The repository's suggested spec structure is present.
- Actual `core/errors.ts`, `db/entities/index.ts`, `app/server/container.ts` and package manifests
  confirm Money, Clock, AuditLog, permissions and auth entities are absent. E01 is a specified
  prerequisite, never described as implemented. Phase 2 waits for E01 Phase 2 and the CLI step
  for runtime dependencies. No implementation claim is made from a documentation review.
- Scope ends at pure Money/pricing, settings storage, settings service/CLI and audit. Lifecycle
  helpers, webhook deduplication and payment execution belong to payments-foundation/#18/#20/#22;
  E05 screen/manual-note process belongs to #25. The pre-Checkout snapshot is a consumer monetary
  invariant, not a payment lifecycle implementation step.
- Q5 grandfathering, fee 0–99.99%, whole-PLN pricing and fee deducted from the total preserve
  approved Q1–Q6. R18's note stays active. VAT/gross-price labelling and #32 erasure remain paid/
  public-launch gates; they do not block pure Money/settings implementation.

## Backward compatibility audit

Every planned step was checked against all six protected surface families and the internal
contracts. `A` = additive, `U` = untouched. No rename/removal or deprecation bridge is needed.

| Phase / step | Exports §1 | HTTP §2 | DB §3 | Env §4 | npm §5 | Config §6 | Internal contracts |
|---|---|---|---|---|---|---|---|
| P1 / 1 Money | A | U | U | U | U | U | U |
| P1 / 2 pricing | U | U | U | U | U | U | A: lint boundary |
| P2 / 3 entity/migration | U | U | A | U | U | U | A: entity registry |
| P2 / 4 service/audit | U | U | A | U | U | U | A: Cradle, audit action, permission |
| P2 / 5 CLI | U | U | U | U | A | U | U |
| P2 / 6 integration | U | U | U | U | U | U | U: existing 100% gate retained |
| P3 / 7 documentation | U | U | U | U | U | U | A: document new contracts |
| P3 / 8 capability/archive | U | U | U | U | U | U | U |

Generated migration/snapshot and new checks remain required; applied migrations immutable.
Rollback is disposable/pre-adoption only; future booking references prohibit dropping versions.
Keep dependency direction, scoped DI, server-only boundaries, root env loading and production
runtime CLI dependencies. No protected configuration key, environment meaning, current route,
export or validation threshold changes in this documentation commit.

## Validation

Documentation-only correction: lint, typecheck and build passed; all 154 tests passed with 100%
statement/branch/function/line coverage. Independently checked the integer rounding, maximum
safe amount and 0.07% parsing examples with Node assertions. Results are also recorded in the
same commit's existing domain-foundation journal. Future Money/CLI/DB tests
listed here are implementation obligations, not tests executed by this review. Integration is
not required for this commit because it changes no UI, route, API implementation or database.

Readiness: go
Report: .ai/analysis/pre-implement-2026-12-01-domain-foundation.md
Spec: .ai/specs/2026-12-01-domain-foundation.md

## Product-owner decisions after the review (2026-12-01)

A grilling session with the product owner on the revised spec found ten choices that the review
had settled as technical defaults or left implicit. They are recorded as Q7–Q16 in the spec:

| Spec Q | Decision | Spec impact |
|---|---|---|
| Q7, Q14 | Whole-percent fees only (0–99%), still stored as `feeBasisPoints` | Service rule and DB check `fee % 100 = 0 AND fee <= 9900`; `--fee` grammar `^\d{1,2}%?$`. This supersedes the "fee 0–99.99%" wording above. Money's general bp helpers and their rounding tests are unchanged |
| Q8, Q16 | Fee increases (incl. a promotion's end) announced ≥15 days ahead (P2B, counsel to confirm); bounds changes need no notice | Operator process in Risks and the #25 traceability row; no code |
| Q9, Q15 | `set` previews and asks `Apply? [y/N]`; `--yes` skips; non-TTY without `--yes` refuses | New read-only `preview()` (steps 0–5, no lock, revalidated by `change()`), CLI `confirm`/`isInteractive` deps, two new Delta scenarios, e2e children pass `--yes` |
| Q10 | Keep `cli:<osUser>` attribution | Risk note: personal server accounts, or the founder named in `reason` |
| Q11 | VAT/gross labelling deferred; owner: product owner, before the #20 spec is approved | Owner and deadline in Risks and Open questions |
| Q12 | No cross-duration bounds rule | None (already independent) |
| Q13 | Mistaken snapshots are never edited; manual compensation via the R18 note | Edge-case row, Risks, #25 traceability |

Backward-compatibility audit unchanged: all additions stay additive (`preview` is a new internal
service method; the stricter fee check ships in the same, not yet applied, migration).
Readiness stays **go for Phase 1**, with Phase 2 blocked on E01.
