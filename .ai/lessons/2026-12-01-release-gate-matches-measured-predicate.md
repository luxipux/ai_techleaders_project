# A measurement's release gate must make its predicate true for users

## Context
E02-S03 defined D18's "published a bookable session" as offer readiness (public profile, prices,
an offerable slot), while booking itself ships later in E03-S02 (#20). The batch-1 release gate
only waited for S02/S03, so mentors would have been counted "bookable" while no mentee could book.
A cross-spec review missed it; the product owner closed it in the post-review grilling (S03 Q15).

## Finding
When a metric's predicate is a proxy for a user-visible capability, a gate that waits only for the
proxy lets the experiment run in a state the metric's name misdescribes, and degrades the subjects'
experience (unbookable slots expiring during the window).

## Lesson / How to apply
For every measured window (D18 and similar), list which stories must be live for the predicate's
plain-language meaning to hold, and check the release gate names all of them. Raise a gap as a
product question rather than silently widening or narrowing the gate.

Related: `.ai/specs/2026-12-01-mentor-prices-and-slots.md` (Q15), `.ai/runs/2026-12-01-mentor-prices-and-slots.md`
