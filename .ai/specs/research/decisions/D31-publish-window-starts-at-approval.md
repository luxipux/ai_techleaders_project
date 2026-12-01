# D31 — The two-week publish window starts at founder approval of the mentor's profile
- Date, owner: 2026-12-01, the product owner; proposed in the mentor-profile spec
  (`.ai/specs/2026-12-01-mentor-profile.md`, E02-S02, open question Q11)
- Supersedes (partially): R17 / D18, only the start of the two-week window. Their wording, from
  `product-brief.md` (`decisions/D18-a03-accepted-with-invitation-check.md` is cited there but
  absent from the repository, #33):
  - R17: "Invitations go out in batches of 20, and each asks the mentor to publish at least one
    bookable session within two weeks of accepting."
  - D18: "... at least one bookable session within two weeks of accepting; invitations in batches
    of 20."

  Batches of 20, the two-week length, the ask itself and D18's stop rule stay.
- Decision:
  1. A mentor's two weeks to publish a bookable session start when a founder approves the first
     publication of their profile (E02-S02), not when they accept the invitation.
  2. The start is recorded once on the accepted invitation and never reset (deleting and
     recreating a profile does not restart it). If the mentor's profile is already approved when
     they accept, for example on a re-invitation, the window starts at acceptance.
  3. For D18, an accepted mentor whose window has not started 14 days after acceptance counts as
     not published, and stays counted that way even if their profile is approved later. A late
     approval still gives the mentor their own 14-day deadline. This keeps every acceptor in
     D18's denominator (product owner, 2026-12-01).
- Why: E02-S02 adds founder approval before a profile's first publication. With the window
  starting at acceptance, the founders' approval time would come out of the mentor's two weeks,
  and D18's stop rule would partly measure founder latency instead of A03.
- Review trigger: removal of founder approval, D18's first-batch readout showing many accepted
  mentors who never submit a profile, or misses caused by approvals later than 14 days after
  acceptance.
- Required path to change: a superseding record approved by the product owner.
- Status: active — approved by the product owner, 2026-12-01.
