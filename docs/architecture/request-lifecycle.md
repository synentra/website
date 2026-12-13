---
id: "request-lifecycle"
title: "Request Lifecycle"
sidebar_position: 2
slug: "request-lifecycle"
description: "Request Lifecycle — Synentra v2 documentation."
---

This page describes the logical lifecycle of a governed invocation, from submission through evaluation, admission, dispatch, and inspection. The sequence is conditional: target dispatch occurs only after governance and durable admission succeed.

## Sequence

```mermaid
sequenceDiagram
  participant C as Caller
  participant S as Synentra
  participant R as Reviewer
  participant W as Worker
  participant T as Target
  C->>S: Submit operation and arguments
  S->>S: Authenticate and evaluate
  alt Review required
    S-->>C: Review with approval ID
    R->>S: Approve or reject
    C->>S: Resume approved invocation
  end
  S->>S: Check authority and admit durably
  S-->>C: Invocation ID and pending state
  W->>S: Claim and revalidate work
  W->>T: Dispatch authorized request
  T-->>W: Response or uncertain exchange
  W->>S: Record execution result
  C->>S: Inspect invocation
  S-->>C: Decision, approval, execution and outcome
```

The diagram omits internal persistence and evaluator calls for readability. Denied requests and rejected approvals terminate without target dispatch. A review decision pauses the normal path until the approval workflow has completed and the invocation is resumed.

## 1. Submission and identity resolution

A caller submits an operation request through a supported ingress transport. The transport layer parses the request and establishes the authenticated principal using the configured identity integration.

Identity resolution produces the agent identity and security scope used by downstream governance. These values must come from validated authentication and trusted server-side mappings—not from arbitrary request-body fields, tool arguments, or caller-provided headers.

Authentication answers who is calling. It does not, by itself, authorize the requested operation or establish permission to use a target credential.

## 2. Normalization and governance evaluation

Synentra normalizes the transport-specific input into the internal request representation. Normalization and binding/resource resolution establish which configured operation and target context the request refers to.

The governance pipeline can include:

- quarantine and hard-restriction checks;
- configured intent classification or intent-provider evidence;
- trust and risk evaluation;
- resource resolution and effect planning;
- bounded-effect or budget checks;
- policy evaluation; and
- obligations or additional controls required by the applicable configuration.

Not every deployment necessarily registers or enables every extension. The configured pipeline and its ordering are implementation- and version-dependent; extension metadata alone does not prove that a provider is available or invoked.

The evaluation result is one of:

| Decision | Meaning |
| --- | --- |
| `allow` | Evaluation permits the request to proceed to admission, subject to freshness and authority checks. |
| `review` | The request requires a human decision before it can continue. |
| `deny` | The request is rejected and must not be dispatched to the target. |

A decision is evidence about the request at evaluation time. It is not a durable execution authorization that can be replayed indefinitely.

## 3. Human review

When the decision is `review`, Synentra creates or exposes an approval workflow and returns the approval identifier needed to track the review. An authorized reviewer approves or rejects the request through the review interface.

Approval and invocation are separate concepts:

- the **invocation** tracks the requested operation through its lifecycle;
- the **approval** tracks the human decision associated with a review requirement.

After approval, the caller resumes the approved invocation. Approval does not bypass admission or worker-side revalidation. If relevant authority changes while the request is waiting—for example, a grant is revoked or the active governance revision changes—the request can still fail to proceed.

A rejected approval terminates the path before dispatch. Approval must be performed by an identity authorized for the relevant review action; possession of an approval identifier alone should not be treated as reviewer authority.

## 4. Admission and durable acceptance

Before admission, Synentra verifies that the decision is sufficiently fresh and that the required authority is still valid. Current checks include the active governance revision, grants, quarantine state, and budget availability.

For a successful admission, Synentra persists the invocation, the authorized execution snapshot, the execution claim/state, the audit entry, and durable dispatch work as part of the admission boundary. If required checks fail, Synentra must not commit a partially authorized dispatchable operation.

The caller receives an invocation identifier and a pending state. This indicates that Synentra has accepted the work durably; it does not indicate that a worker has dispatched it or that the target has completed it.

Where bounded effects, reservation protects the configured aggregate authority across concurrent submissions. The exact reservation and release semantics are governed by the implementation and the relevant lifecycle transitions.

## 5. Worker claim and revalidation

A background worker selects eligible durable work and claims it. The claim coordinates ownership of the work and is subject to a configured claim lifetime.

Before external dispatch, the worker revalidates the authority required for execution. This protects against changes since the original evaluation or admission, including:

- a newer active governance revision;
- expired or revoked grants;
- quarantine or other restrictions;
- changes to credential authority or the applicable binding; and
- loss or expiry of the worker's claim.

A previously allowed or approved request can therefore be prevented from dispatching. This is an intentional security property, not necessarily a processing defect.

## 6. Credential resolution and target dispatch

After successful revalidation, the execution path resolves the permitted credential from the configured credential binding and secret provider. The durable snapshot preserves the relevant credential authority/reference, not the raw secret value.

The selected adapter constructs the target request for the configured protocol. Outbound controls validate the destination and connection characteristics, including the configured checks for DNS resolution, IP addresses, redirects, and HTTPS requirements for credential-bearing requests.

The adapter then performs external I/O. Once the request may have crossed the process boundary, a failure can leave the target-side effect uncertain. A local timeout or exception is not sufficient evidence that the target did not execute the operation.

## 7. Result recording and outcome verification

Synentra records transport/execution evidence such as a response, a failure before dispatch, or an unknown result when the exchange cannot be determined reliably.

Transport status and business outcome are different dimensions:

- **Transport/execution status** describes what Synentra knows about the request/response exchange.
- **Outcome verification** describes what a configured verifier can establish about the target-side effect.

A successful HTTP or MCP exchange does not automatically prove that the intended business state was committed. Similarly, an unknown transport result may later be clarified by reading authoritative target state.

Outcome verification is a separate step and must not be confused with repeating the mutation.

## Identifiers and state dimensions

Keep the identifiers and state dimensions distinct:

| Identifier or state | Role |
| --- | --- |
| Invocation ID | Tracks the caller's governed request through the lifecycle. |
| Approval ID | Identifies the human-review decision. |
| Execution ID | Identifies the execution record used for execution inspection. |
| Decision | `allow`, `review`, or `deny`; records the governance evaluation result. |
| Transport state | Records the execution/dispatch progression. |
| Verification status | Records the result of checking the target-side outcome. |

The invocation response does not necessarily expose every internal record identifier. Use the identifier documented for each API operation rather than assuming that one identifier can be substituted for another.

Baseline transport states include `not started`, `claimed`, `dispatching`, `responded`, `failed before dispatch`, `unknown`, and `cancelled before dispatch`. Verification has its own status and lifecycle; it is not another transport state.

## Simulation

Simulation runs normalization and governance evaluation without admitting the requested action for execution. It may still invoke evidence providers and write audit records, so it should not be assumed to be side-effect-free in the broadest sense.

A simulated `allow`:

- does not create dispatchable work;
- does not reserve execution capacity or budget;
- does not guarantee that a later real request will be admitted; and
- does not guarantee that the same decision will be reached if manifests, grants, evidence, or runtime state change.

Use simulation to inspect an evaluation, not as a pre-authorization token for a future invocation.
