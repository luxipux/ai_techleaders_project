# Verify vendor facts that justify a product decision

## Context
Stripe Connect onboarding spec (E02-S04). The draft created non-PL mentors with the `recipient`
service agreement, and Q5 (EEA + UK) was justified by "no cross-border payout fee from a Polish
platform". Neither was checked against Stripe's docs.

## Finding
Stripe's cross-border payouts page forbids cross-border payouts to `recipient` accounts, and an
accepted agreement can never be changed, so every non-PL mentor would have needed a new account.
Stripe's PL pricing lists cross-border payouts "from 0.25%", so the fee rationale was unproven too.
A wrong rationale makes a product decision look settled when it is not.

## Lesson / How to apply
- Before recording a product decision whose reason is a vendor fact (eligibility, fees, API
  behaviour), open the vendor's current page and link it in the decision row.
- If the fact can't be confirmed, label it as unverified and turn it into a pre-live gate. Don't
  state it as the reason for the decision.
- Irreversible vendor parameters (agreements, account types, country) get a test-mode smoke
  gate before any real account exists.
- When a review overturns the rationale, take the decision back to the product owner; don't
  just reword the row.

Related: [run journal](../runs/2026-12-01-stripe-connect-onboarding.md),
[spec](../specs/2026-12-01-stripe-connect-onboarding.md)
