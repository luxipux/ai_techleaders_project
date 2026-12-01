# Fence reset eligibility before external deletion

## Context
Stripe Connect onboarding review against the merged payments and mentor-offer designs.

## Finding
Checking ever-ready before HTTP deletion allows a concurrent refresh to mark ready meanwhile.
A reset marker alone also fails: a second reset can clear it while another DELETE is in flight.
An early webhook can advance beyond account_created's target, which makes a later transition
illegal rather than unchanged. A rejection can race a D18 predicate read unless both serialize.

## Lesson / How to apply
Persist reset intent identity and a delete-requested boundary before external deletion; after
that boundary no runner may cancel the marker. Commit fenced payable/ever-ready refusal evidence
before returning an error, preserving sticky states without invoking illegal transitions.
Refuse reset while creation identity is unresolved, and never retry expired create keys after a
negative account scan. Re-read state/id before attachment; unchanged covers the exact transition
target only. Serialize blocked-state writes with stamp writers on User before account locks.
A provider mapper needs actionable-due, ever-ready and missing-resource cases with deterministic
race oracles. Use a fixed backfill cutoff so capped passes have an observable completion condition.

Related: [review](../analysis/pre-implement-2026-12-01-stripe-connect-onboarding.md),
[spec](../specs/2026-12-01-stripe-connect-onboarding.md).
