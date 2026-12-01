# Order state-dependent column writes around lifecycle transitions

**Context:** Stripe Connect onboarding spec (E02-S04), fresh-context review.

**What happened:** The draft set the country and then transitioned `unsupported → not_created`.
It also set `first_ready_at` "with" `verify`. `LifecycleService` flushes the unit of work before
its status UPDATE, and PostgreSQL checks CHECKs per statement. So the country was written while
the status was still `unsupported`, which the CHECK forbids. The status UPDATE to `ready` also
ran before `first_ready_at` existed. Both legal transitions would have failed at runtime.

**Rule:**
- For every CHECK that ties a column to a status, state the write order per transition:
  - a column the *old* state forbids is written after the transition;
  - a column the *new* state requires is written and flushed before the transition.
- Pin each such order with a real-database test through the service.
- When an external create call may already have reached the provider, freeze its inputs
  (persist a `…_requested_at` marker first). Match provider metadata only to rows still
  awaiting creation.
- A mapper from a provider snapshot to states needs a test table covering every rule from every
  non-terminal state. "Verifying" codes are not "needs action".
