---
id: "execution-guarantees"
title: "Durability, Retries, and Outcomes"
sidebar_position: 3
slug: "execution-guarantees"
description: "Durability, Retries, and Outcomes — Synentra v2 documentation."
---

Synentra provides durable admission and controlled dispatch, but it cannot by itself guarantee exactly-once effects in an arbitrary external system. The key distinction is between **durably recording work inside Synentra** and **knowing whether a remote target performed the requested effect**.

## Admission boundary

The admitted transaction records the invocation, authorized snapshot, execution claim/state, audit entry, and durable dispatch work. Admission is the point at which Synentra has durably accepted the operation for later processing.

The admission boundary is designed to avoid committing a partially authorized operation when required checks fail. The invocation and dispatch work must be persisted consistently so that a worker can discover the accepted work after a process restart.

The authorized snapshot captures the operation, target, arguments, governance revision, and credential authority needed to interpret and dispatch the admitted request. It preserves authorization context; it is not a copy of raw credentials or every deployment setting. Secret material is resolved through the configured credential/secret provider at execution time.

Admission does not mean:

- the worker has claimed the work;
- the target has received the request;
- the target has committed the requested mutation; or
- the final business outcome has been verified.

## Dispatch boundary and the uncertainty window

The worker persists dispatch ownership and marks the outbox record processed before external I/O. This ordering is deliberately conservative: after the process crosses the dispatch boundary, automatically replaying the same mutation could duplicate an effect that the target has already performed.

There is an unavoidable uncertainty window around remote I/O. For example:

1. Synentra records that dispatch is about to occur.
2. The worker sends the request.
3. The target performs the operation.
4. The response is lost, or the worker terminates before recording it.

After restart, Synentra may know that dispatch was initiated but may not know whether the target committed the effect. Treating this as a definite failure and automatically replaying the mutation would be unsafe unless the target provides a reliable deduplication or reconciliation mechanism.

A process failure after the dispatch boundary can therefore leave work in an `unknown` state. Durable execution is not an exactly-once guarantee for an external system.

## Delivery semantics

The design favors avoiding an unsafe automatic replay of a potentially effective mutation over blindly retrying every unconfirmed dispatch. This is not equivalent to a universal at-most-once guarantee: network intermediaries, target behavior, adapter behavior, and target-side processing can all affect what actually happens.

The practical guarantee is narrower:

- Synentra durably records admission before asynchronous processing.
- Worker ownership and dispatch state are persisted to coordinate processing.
- The outbox is not automatically replayed after it has crossed the configured dispatch boundary.
- A remote effect can remain uncertain if the exchange fails after dispatch may have begun.
- Target-side idempotency and outcome verification are separate mechanisms.

Do not describe this model as exactly-once delivery or exactly-once execution.

## Idempotency

Mutating requests require an `Idempotency-Key`. Synentra deduplicates requests using a scope that includes the agent, security scope, operation, and key. Reuse of the same scoped key with a different request digest is a conflict rather than a new operation. The baseline retention period for these idempotency records is 24 hours.

The request digest binds the key to the request content used by the implementation. Clients should therefore reuse the same key only when retrying the same logical request, and generate a new key for a distinct intended mutation.

Synentra-side idempotency prevents duplicate admission within its configured scope and retention window. It does not prove that the target itself will deduplicate requests.

If the target supports idempotency, the adapter may forward an appropriate key according to the target's contract. Forwarding a header or token is not evidence that the target honors it, scopes it correctly, or retains it for the same period. Confirm target semantics independently.

After the retention window expires, Synentra may no longer have the deduplication record needed to recognize a repeated key. Clients should not rely on the baseline retention as a permanent uniqueness guarantee.

## Cancellation

Cancellation is limited to eligible work that has not crossed the dispatch boundary. When cancellation succeeds, Synentra releases the applicable reservations according to the implemented cancellation path.

Cancellation is not a remote rollback. Once dispatch may have started, cancelling local tracking cannot reliably undo an external effect. A target-specific compensating operation, if one exists, is a separate business action and must be governed as such.

Clients should inspect the current invocation state before assuming cancellation is still possible.

## Outcome reconciliation

Reconciliation uses the configured outcome verifier to read authoritative evidence from the target or another trusted source. It does not repeat the original mutation.

The inspected handler records verification evidence without automatically replacing the transport status or settling every reservation. Consequently, a verified business outcome and the transport state can legitimately communicate different facts. For example, the transport may remain `unknown` while a verifier later confirms that the target-side effect exists.

Verifier quality depends on the evidence source and its semantics. A verifier should distinguish at least:

- evidence that the intended effect is present;
- evidence that the effect is absent;
- evidence that is inconclusive or unavailable.

Do not translate a missing record or failed verification query into proof that the mutation did not occur unless the target's consistency and query semantics make that conclusion valid. Eventual consistency, delayed indexing, and partial reads can make an immediate negative result inconclusive.

## Retries and client behavior

Clients should treat the invocation identifier as the handle for tracking accepted work. Poll or inspect the existing invocation rather than submitting a fresh mutation simply because the initial response was delayed.

Recommended client behavior:

1. Generate and persist an idempotency key before submitting a mutation.
2. If the admission response is lost, retry the same logical request with the same key within the documented retention window.
3. If an invocation ID is returned, inspect that invocation to learn its current state.
4. If the result is `unknown`, use the configured reconciliation path before deciding whether a new mutation is safe.
5. Do not create a new idempotency key merely to bypass an unresolved prior attempt.

A retry of the HTTP request to Synentra and a retry of the external target mutation are not the same operation. The former can be used to recover a lost admission response when the same idempotency key is reused; the latter can duplicate a remote effect if the original dispatch actually succeeded.

## Worker claims and operational tuning

The baseline claim lifetime is 60 seconds. The worker reads up to 20 eligible records with fewer than five attempts. These are implementation defaults, not universal service-level guarantees.

A claim lifetime must be considered alongside the duration of adapter calls, worker scheduling delays, process pauses, and clock behavior. If a claim expires while work is still being processed, the actual implementation's ownership checks determine whether another worker can claim it. Validate this behavior under the exact release and persistence provider before deploying multiple workers or replicas.

Do not infer that the worker provides parallel-safe active-active execution merely because it uses durable claims. Test concurrent claims, process termination, lease expiry, database failover, and recovery from partially completed dispatches.

## Backup, restore, and key management

The database contains governance and execution state needed to interpret accepted work and audit history. Encryption keys or other key material may be required to read protected persisted data or resolve protected references.

Back up the database and the corresponding encryption/key material as a coordinated recovery set. Restoring one without the other can make persisted records or secret references unusable. Define and test restore procedures, retention, access controls, and key-rotation compatibility before relying on backups for production recovery.

## What operators should monitor

At minimum, operational monitoring should distinguish:

- time spent awaiting admission, review, and worker claim;
- work that remains claimed or dispatching beyond expected durations;
- `unknown` execution results requiring reconciliation;
- failed-before-dispatch work, which is materially different from uncertain post-dispatch work;
- idempotency conflicts and duplicate submissions;
- verifier failures or inconclusive evidence; and
- worker claim expiry, repeated attempts, and persistence errors.

Correlate events using invocation, approval, and execution identifiers where available. Avoid logging credentials or sensitive request payloads.

Validate all defaults and multi-instance behavior against the exact deployed version rather than inferring guarantees from configuration names.
