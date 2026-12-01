# A deadline clock needs the capability it measures to be live

## Context
Grilling the E02-S01 mentor-invitations spec: the publish-by clock (acceptance + 14 days) starts
when a mentor accepts, but publishing a bookable session only arrives with E02-S02/S03.

## Finding
If a feature that starts a deadline ships and is used before the capability the deadline measures,
the clock runs against something users cannot do. A measurement built on it (D18's "fewer than 5
of the first 20 publish within two weeks" stop rule) then measures the release schedule, not the
hypothesis, and can trigger a wrong product decision.

## Lesson / How to apply
- When a spec starts a clock or measurement, name the capability it measures and check that it
  ships first. If it doesn't, write a release gate into Dependencies and Risks (operational or
  coded, owner's choice) before the spec is approved.
- Ask the product owner which gate they want; don't assume the order stories merge in.

Related: [mentor invitations spec](../specs/2026-12-01-mentor-invitations.md) (grilling Q9),
[run journal](../runs/2026-12-01-mentor-invitations.md)
