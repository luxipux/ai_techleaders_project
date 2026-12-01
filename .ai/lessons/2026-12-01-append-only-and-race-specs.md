# Append-only tables, race tests and domain error codes in specs

## Context
Fresh-context review of the domain-foundation spec (Money and versioned operator settings) found
three design gaps that looked fine to the author.

## Finding
- A row-level `BEFORE UPDATE OR DELETE` trigger does not fire on `TRUNCATE`, so it does not make
  a table append-only.
- Two spawned CLI processes almost never race: `tsx` startup serializes them, so a "concurrent"
  e2e test passes through the stale-version check and never exercises the unique-violation path.
- Core's `ValidationError`/`NotFoundError` (and E01's `ConflictError`) take a *message* and
  hard-code the *code*, so `ConflictError("settings_changed")` does not produce the code
  `settings_changed`.

## Lesson / How to apply
- Append-only guards need a row trigger for UPDATE/DELETE plus a statement trigger for TRUNCATE,
  and an e2e test of all three.
- Make race tests deterministic: hold a conflicting transaction open with `pg`, start the command,
  wait for it to block (`pg_stat_activity`), then commit and assert.
- When a spec needs a domain-specific error code, define an `AppError` subclass with that code;
  don't pass codes as messages to the generic errors.

Related: [domain-foundation spec](../specs/2026-12-01-domain-foundation.md),
[run journal](../runs/2026-12-01-domain-foundation.md)
