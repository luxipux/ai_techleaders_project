# Count potential capacity separately and make time oracles executable

## Context
Cross-spec review of mentor prices/slots found a D18 failure on partially filled batches,
an off-grid successful overlap example, and time criteria tied to dates outside the horizon.

## Rule
- Before declaring a cohort failed, include unused capacity that can still enter it. Keep that
  capacity separate from the denominator and the per-record outcome partition; resolve which
  cohorts can accept new records from the actual writer contract.
- Intersect every constraint when writing acceptance examples: grid, duration, horizon, role,
  approval and deadline precedence. A valid interval example may be an invalid publish input.
- Pin a fixed clock for date-dependent scenarios. Compare durations/overlaps as UTC elapsed
  time, name calendar-zone horizons explicitly, and label ambiguous endpoints with UTC offsets.
- Release first-event recording together with the capability it observes; checkpoint phases
  cannot become independently usable releases before evidence hooks exist.

Related: [review](../analysis/2026-12-01-mentor-prices-and-slots-review.md).
