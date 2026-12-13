---
id: "system-overview"
title: "System Overview"
sidebar_position: 1
slug: "system-overview"
description: "System Overview — Synentra v2 documentation."
---

Synentra is an **intent-aware runtime governance gateway** placed between agents or clients and the APIs or MCP servers they are permitted to use. It separates three responsibilities:

1. **Request evaluation** determines whether a proposed operation is allowed, denied, or requires human review.
2. **Durable admission** converts an approved decision into persisted work that can be claimed by an execution worker.
3. **Governed execution** revalidates authority, resolves credentials, applies outbound controls, and dispatches the operation to its target.

These are logical responsibility boundaries within the runtime. They do not imply that each boundary is a separate process, service, or independently scalable microservice. External callers and target systems remain outside the Synentra runtime boundary.

![Synentra Architecture](../img/architecture.jpg)

Solid arrows represent request and execution flow. Dashed arrows represent dependencies, persisted state, or telemetry. The diagram is a responsibility-level view; it does not specify deployment topology, transaction isolation, or every internal call.

## Runtime responsibilities

### Request evaluation

The request path establishes the security context and evaluates the proposed operation before any target-side action is dispatched.

- **Authentication and identity resolution** establish the authenticated agent and applicable security scope from the configured identity mechanism. Caller-supplied fields must not be treated as proof of identity or authority.
- **Normalization and binding resolution** translate the incoming transport request into a canonical operation request. This includes resolving the operation and the applicable target/binding context.
- **Governance evaluation** considers the configured controls, which can include quarantine and hard restrictions, intent evidence, trust and risk signals, resource resolution, effect planning, obligations, and policy evaluation.
- **Decision production** returns one of the platform's decision outcomes: `allow`, `review`, or `deny`.

The exact evaluators that participate depend on deployment configuration and registered implementations. A configured extension point is not necessarily active merely because its metadata exists.

An `allow` decision is an evaluation result, not permission to bypass admission or execution-time checks. It is subject to freshness and authority revalidation later in the lifecycle.

### Durable admission

Admission is the boundary between an evaluated request and work that Synentra has committed for asynchronous execution.

Before committing, Synentra checks that the decision is still usable and that the relevant authority remains valid. Checks described by the current implementation include the active governance revision, grants, quarantine state, and budget availability.

A successful admission persists the invocation and its authorized execution context, together with the durable dispatch work and associated records. The intent is that a worker can later act on the admitted request without reconstructing authorization from untrusted caller input.

Admission is not target execution. A successful admission means that Synentra has durably accepted work; it does not mean that the target has received, completed, or committed the operation.

### Governed execution

A worker claims eligible admitted work and revalidates the authority needed to dispatch it. Revalidation matters because a prior decision or approval can become stale: a manifest can change, a grant can expire or be revoked, a credential binding can change, or the agent can be quarantined.

The execution path then:

- uses the admitted operation, target, arguments, revision, and credential-authority snapshot;
- resolves the actual credential through the configured secret/credential provider rather than persisting raw secret material in the snapshot;
- selects the transport adapter appropriate to the target protocol, such as HTTP or MCP;
- applies outbound destination and connection controls before sending the request; and
- records the transport result separately from any later verification of the target-side outcome.

A transport response is evidence about the exchange, not necessarily proof that the requested business effect was committed. Conversely, a timeout or connection loss does not prove that the target did not perform the operation.

## Governance and authority model

Synentra uses multiple kinds of configuration and persisted authority. They serve different purposes and should not be collapsed into one configuration object.

| Concern | Purpose |
| --- | --- |
| Deployment configuration | Selects and configures infrastructure providers, host behavior, and runtime services. |
| Governance bundle / manifest | Defines the governed operations, targets, bindings, profiles, restrictions, and policies used during evaluation. |
| Grants and task authority | Constrain which agents may perform which operations and under what scope or limits. |
| Credential bindings | Associate an eligible target/operation context with a versioned secret reference and credential authority. |
| Invocation and execution records | Preserve the admitted request, processing state, decisions, and execution evidence. |

The authenticated identity, the authorization to invoke an operation, the target selection, and the authority to use a credential are related but distinct. A caller must not be able to elevate one by supplying values in request arguments or metadata.

## Persistence and audit

SQLite and PostgreSQL are supported persistence providers. Persistence is used for governance and execution records, including the state needed to admit and process work. The exact operational characteristics—such as concurrency behavior, isolation, backup strategy, and multi-instance suitability—depend on the selected provider and its configuration.

Audit records connect governance decisions with subsequent admission and execution activity. Audit data should be correlated using the identifiers exposed for the relevant lifecycle stage; invocation, approval, and execution identifiers are not interchangeable.

The execution snapshot is an authorization and dispatch record. It is not intended to be a backup of raw credentials or a complete copy of all deployment configuration.

## Observability

Logs, metrics, and traces provide operational visibility into evaluation, admission, worker activity, adapter calls, and outcome verification. OpenTelemetry collection is not implied merely by the existence of instrumentation packages or abstractions: the relevant startup registration and exporters must be configured and enabled in the deployed version.

Avoid logging raw credentials, authorization headers, or sensitive request arguments. Prefer stable identifiers, diagnostic codes, state transitions, and appropriately redacted metadata.

## Deployment and scaling considerations

The logical runtime boundaries can be deployed within one host while using a shared database and external services. Do not infer horizontal scalability or safe active-active execution solely from the presence of a worker or a PostgreSQL provider.

Before running multiple instances, validate the actual claim/lease implementation, uniqueness constraints, transaction behavior, clock assumptions, and recovery behavior under concurrent workers. Also validate that every instance uses compatible governance revisions, encryption/key material, and provider configuration.

See [Request Lifecycle](request-lifecycle) for the ordered processing stages and [Durability, Retries, and Outcomes](execution-guarantees) for the limits of the execution guarantees.
