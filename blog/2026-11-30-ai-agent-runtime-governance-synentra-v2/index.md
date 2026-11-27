---
slug: ai-agent-runtime-governance-synentra-v2
title: "What Runtime Governance Means in Synentra V2"
description: "Understand how runtime governance separates identity, operation authorization, review, execution, and outcome verification."
authors: maintainers
tags: [AI agent security, Runtime governance, MCP, Authorization, Software architecture]
date: 2026-11-30
image: /ai-agent-runtime-governance.png
---

![Reverse Proxy Design for AI APIs](./ai-agent-runtime-governance.png)

*Why authenticating an AI agent is not enough to authorize everything it can do.*

<!-- truncate -->

## 1. Authentication is not enough
Imagine an AI agent with a valid token and access to an inventory API. It can read inventory, update quantities, change product descriptions, or delete records. Authentication tells us who is making the request; authorization asks whether that principal is allowed to perform the operation. Agent systems add contextual questions: should this particular operation be permitted given the declared purpose, target, resource, trust context, and policy?

Intent is evidence—not authority. Natural-language instructions cannot independently establish permission.

## 2. Runtime governance
Runtime governance evaluates and enforces an operation at the moment an agent requests it. Relevant elements include identity, intent, trust, risk, operation, policy, review, execution, and audit.

| Element | Responsibility |
|---|---|
| Identity | Establish the invoking principal |
| Intent | Contextual evidence of purpose |
| Trust / risk | Inputs to policy evaluation |
| Operation | Identify the requested action |
| Policy | Decide whether it is permitted |
| Review | Human decision where required |
| Execution | Control the dispatch lifecycle |
| Audit | Preserve relevant decision and execution evidence |

## 3. Architectural placement
Conceptually: Agent → identity resolution → governance decision → admission/execution → external HTTP or MCP target. ALLOW can proceed toward execution, REVIEW pauses pending authorized review and revalidation, and DENY stops before dispatch. The diagram below is conceptual, not a claim about every handler's exact sequence.

```mermaid
flowchart TD
 A[AI Agent / MCP Client] --> B[Governance Entry]
 B --> C[Identity and Context]
 C --> D[Policy Evaluation]
 D --> E[ALLOW]
 D --> F[REVIEW]
 D --> G[DENY]
 E --> H[Admission and Execution]
 F --> I[Approval and Revalidation]
 I --> H
 H --> J[External HTTP or MCP Target]
 H --> K[Execution Records]
 J --> K
 K --> L[Independent Outcome Verification]
```

## 4. Responsibility boundaries
- **Identity provider:** authenticates the calling agent/application.
- **Gateway and network:** routing, network controls, and infrastructure security remain relevant.
- **Synentra:** governs registered operations through targets, operations, bindings, profiles, restrictions, and policies.
- **MCP server:** separately operated; implements tools and domain validation.
- **Upstream service:** retains its own business rules and resource authorization.

## 5. GovernanceBundle
Synentra v2 configuration uses the GovernanceBundle model. Its concepts include profiles, targets, operations, bindings, restrictions, and policies. An inspected filesystem sample declares:

```yaml
apiVersion: synentra.io/v2alpha2
kind: GovernanceBundle
metadata:
  name: filesystem-governance
  version: "1.0.0"
```

The sample's `filesystem.read_file` operation is read-only, uses a request/response execution model, references a profile and policy, and requires a path. A binding connects that canonical operation to the MCP tool `read_file`. The canonical operation contract and target-specific implementation are separate.

Inspect the [v2 filesystem sample](https://github.com/synentra/synentra/blob/main/samples/v2/filesystem-standard/filesystem-standard.yml). It is not a self-contained filesystem service.

## 6. Read and delete are different authorities
The sample demonstrates a read policy for the example `coding-agent` principal and a separate deletion operation with a review policy. Reading a file should not automatically authorize deletion. The external server must still enforce its own workspace boundaries.

## 7. Authorization is not execution
A decision, execution claim, dispatch, upstream response, and business outcome are different facts.

| Event | What it establishes |
|---|---|
| `allow` | Governance permits progression |
| `claimed` | Execution ownership/admission acquired |
| `dispatching` | Dispatch attempt begun, where exposed |
| `responded` | Upstream response recorded |
| `unknown` | Effect cannot safely be established |
| `failed_before_dispatch` | Failure before dispatch, when provable |

A timeout after a mutation may mean the upstream effect happened but its response was lost. Blind retries can duplicate effects. Idempotency and reconciliation help; they do not imply universal exactly-once execution.

## 8. Outcome verification
HTTP 200 proves that an HTTP success response was received, not necessarily that the intended business outcome was achieved. Keep governance decision, execution state, HTTP status, retained response, and independently verified outcome distinct. If verification was not performed, say so.

## 9. Credentials and response retention
Agent credentials and target credentials are different. Synentra v2 examples use **LocalVault** (`localvault`), not the obsolete `encrypted-db` name. Response retention should be scoped; target-specific JSON allowlists may retain only selected fields. Verify retention behavior against the selected build.

## 10. What runtime governance does not solve
It does not automatically prevent prompt injection, make a compromised MCP server trustworthy, guarantee exactly-once execution, establish SOC 2/HIPAA/ISO certification, or universally prevent SSRF. Outbound controls, target-side authorization, network restrictions, TLS, redirect and DNS/IP protections, and domain validation remain important.

## Conclusion
The useful architectural question is not only “Can this agent call this API?” but “What is this agent permitted to do, under which conditions, and what evidence will establish what happened?”

[Inspect the Synentra v2 GovernanceBundle example](https://github.com/synentra/synentra/blob/main/samples/v2/filesystem-standard/filesystem-standard.yml).