---
id: "govern-first-api"
title: "Govern Your First API"
sidebar_position: 2
slug: "/quickstart/govern-first-api"
description: "Register a YAML GovernanceBundle and make your first governed HTTP invocation through Synentra."
---

# Govern Your First API

In this guide, you will register an API with Synentra, define which operations an agent can perform, and submit your first governed invocation.

This guide builds on [Run Synentra with Docker](./run-synentra-with-docker). It reuses the local environment created there:

- Synentra — the governance gateway.
- Keycloak — the local identity provider.
- `admin`, `reviewer`, and `agent` — the demo application users.
- `mock-target` — the HTTP service used as the upstream target.

:::info Prerequisite
Complete [Run Synentra with Docker](./run-synentra-with-docker) first. In particular, resolve the OIDC HTTP compatibility note in that guide. The current OIDC resolver requires an HTTPS authority; the HTTP-only Keycloak configuration cannot validate tokens until you use HTTPS or make the documented development-only resolver change.
:::

## 1. Understand the example

The mock target included in the Docker quickstart is a generic HTTP service. It does not implement a business database or persist business records.

It exposes a health endpoint:

```http
GET /health
```

And accepts generic HTTP requests, including:

```http
POST /actions
```

The health endpoint returns a health response. Other requests return information about the received HTTP method, path, headers, and body.

We will register two operations:

| Operation | HTTP request | Governance policy |
|---|---|---|
| `demo.check_health` | `GET /health` | Allow |
| `demo.submit_action` | `POST /actions` | Review |

The second operation is deliberately classified as a mutation. It demonstrates how Synentra can require human approval before dispatching a request.

## 2. Verify the local environment

Start the Docker environment from the directory created in the previous guide:

```bash
docker compose up -d
```

Check the containers:

```bash
docker compose ps
```

Check the Synentra logs:

```bash
docker compose logs --tail=100 synentra
```

Check the mock target:

```bash
docker compose exec mock-target \
  python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:8200/health').read().decode())"
```

Expected response:

```json
{
  "status": "healthy"
}
```

Synentra reaches the mock target through the Docker network using:

```text
http://mock-target:8200
```

Do not use `localhost:8200` in the target configuration. Inside the Synentra container, `localhost` refers to the Synentra container itself.

## 3. Obtain the demo access tokens

The Docker quickstart creates three application users:

| User | Password | Purpose |
|---|---|---|
| `admin` | `admin-pass` | Register and activate bundles |
| `reviewer` | `reviewer-pass` | Review pending operations |
| `agent` | `agent-pass` | Submit governed invocations |

The local Keycloak client is named `synentra-local`.

Obtain an administrator token:

```bash
export ADMIN_TOKEN="$(
  curl --fail --silent -X POST \
    http://localhost:8080/realms/synentra/protocol/openid-connect/token \
    -H "Content-Type: application/x-www-form-urlencoded" \
    -d "client_id=synentra-local" \
    -d "grant_type=password" \
    -d "username=admin" \
    -d "password=admin-pass" \
    | jq -r '.access_token'
)"
```

Obtain an agent token:

```bash
export AGENT_TOKEN="$(
  curl --fail --silent -X POST \
    http://localhost:8080/realms/synentra/protocol/openid-connect/token \
    -H "Content-Type: application/x-www-form-urlencoded" \
    -d "client_id=synentra-local" \
    -d "grant_type=password" \
    -d "username=agent" \
    -d "password=agent-pass" \
    | jq -r '.access_token'
)"
```

Obtain a reviewer token:

```bash
export REVIEWER_TOKEN="$(
  curl --fail --silent -X POST \
    http://localhost:8080/realms/synentra/protocol/openid-connect/token \
    -H "Content-Type: application/x-www-form-urlencoded" \
    -d "client_id=synentra-local" \
    -d "grant_type=password" \
    -d "username=reviewer" \
    -d "password=reviewer-pass" \
    | jq -r '.access_token'
)"
```

Verify that the tokens were obtained:

```bash
test -n "$ADMIN_TOKEN" && echo "Admin token obtained"
test -n "$AGENT_TOKEN" && echo "Agent token obtained"
test -n "$REVIEWER_TOKEN" && echo "Reviewer token obtained"
```

These credentials and the password grant are for local development only.

### Identify the agent ID

The Docker configuration maps the Synentra agent ID claim to the JWT `sub` claim.

The `sub` value is the authenticated user's subject identifier. It is not necessarily the username `agent`.

Decode the agent token:

```bash
python3 - <<'PY'
import os
import json
import base64

token = os.environ["AGENT_TOKEN"]
payload = token.split(".")[1]
payload += "=" * (-len(payload) % 4)

decoded = base64.urlsafe_b64decode(payload)
claims = json.loads(decoded)

print(json.dumps({
    "sub": claims.get("sub"),
    "preferred_username": claims.get("preferred_username"),
    "roles": claims.get("roles"),
    "security_scope": claims.get("security_scope")
}, indent=2))
PY
```

Copy the `sub` value. You will use it in the policy rule as the authorized agent ID.

JWT decoding is for inspection only. It does not verify the token signature.

## 4. Create the GovernanceBundle

Create a file named `demo-governance.yml`:

```yaml
apiVersion: synentra.io/v2alpha2
kind: GovernanceBundle
security:
  requireHttps: false
metadata:
  name: demo-governance
  version: "1.0.0"

spec:
  targets:
    - id: mock-target
      adapterRef: adapter/http
      configuration:
        endpoint: http://mock-target:8200

  operations:
    - id: demo.check_health
      version: "1"
      family: demo
      action: read
      mutability: readOnly
      execution:
        mode: requestResponse
      policyRefs:
        - demo-health-policy
      requiresTaskGrant: false
      inputSchema:
        type: object
        additionalProperties: false
        properties: {}

    - id: demo.submit_action
      version: "1"
      family: demo
      action: submit
      mutability: mutation
      execution:
        mode: requestResponse
      policyRefs:
        - demo-action-policy
      requiresTaskGrant: false
      inputSchema:
        type: object
        additionalProperties: false
        required:
          - message
        properties:
          message:
            type: string
            minLength: 1
            maxLength: 500

  operationBindings:
    - id: demo-health-http
      version: "1"
      operationRef: demo.check_health
      targetRef: mock-target
      configuration:
        method: GET
        path: /health
      canonicalToTarget: {}
      targetToCanonical: {}

    - id: demo-action-http
      version: "1"
      operationRef: demo.submit_action
      targetRef: mock-target
      configuration:
        method: POST
        path: /actions
      canonicalToTarget:
        /message:
          sourcePointer: /message
      targetToCanonical: {}

  restrictions: []

  policies:
    - id: demo-health-policy
      rules:
        - id: allow-demo-check-health-policy
          match:
            agentIds:
              - REPLACE_WITH_AGENT_SUBJECT
            operationIds:
              - demo.check_health
          effect: allow

    - id: demo-action-policy
      rules:
        - id: review-demo-filesystem-read-policy
          match:
            agentIds:
              - REPLACE_WITH_AGENT_SUBJECT
            operationIds:
              - demo.submit_action
          effect: review
```

Replace `REPLACE_WITH_AGENT_SUBJECT` in both policy rules with the `sub` value from the previous step.

For example, if the decoded subject is `abc123`, the policy rule becomes:

```yaml
agentIds:
  - abc123
```

### How the bundle works

**Target**

The `mock-target` target points to the mock HTTP service inside the Docker network.

**Operations**

The bundle defines two canonical operations:

- `demo.check_health` is read-only.
- `demo.submit_action` is a mutation.

**Bindings**

Bindings connect canonical operations to concrete HTTP requests.

For example:

```yaml
configuration:
  method: POST
  path: /actions
```

The mapping sends the canonical `message` argument to the upstream request body.

**Policies**

The health operation is allowed for the registered agent.

The action operation requires review.

There are no allow rules for other agents, so they do not receive permission through these policies.

> The bundle intentionally omits resource resolvers, task grants, effect resolvers, and verification plugins. This keeps the first example focused on operation registration, policy evaluation, and HTTP dispatch.

## 5. Validate the GovernanceBundle

Submit the YAML manifest to Synentra:

```bash
curl --fail-with-body -X POST \
  http://localhost:7080/v2/manifests/validate \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/yaml" \
  --data-binary @demo-governance.yml
```

The validation endpoint checks the manifest before it is stored.

If validation fails, inspect the returned error. Common causes include:

- An adapter reference that is not registered.
- An invalid operation or binding definition.
- A malformed JSON Schema.
- A policy reference that does not exist.
- A mapping that is not supported by the registered adapter.

Do not proceed to activation until validation succeeds.

## 6. Store the bundle

Store the validated bundle:

```bash
curl --fail-with-body -X PUT \
  http://localhost:7080/v2/manifests/demo-governance \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/yaml" \
  -H "Idempotency-Key: 019aef2c-7f21-7b48-ae21-6a3c51e12f09" \
  --data-binary @demo-governance.yml
```

This stores version `1.0.0` of `demo-governance`.

## 7. Activate the bundle

Activate the stored version:

```bash
curl --fail-with-body -X POST \
  http://localhost:7080/v2/manifests/demo-governance/activate \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: 019aef2c-7f21-7b48-ae21-6a3c51e12f09" \
  -d '{
    "version": "1.0.0",
    "expectedActiveRevision": null
  }'
```

For the first activation, `expectedActiveRevision` is `null`.

Activation selects the bundle revision used by subsequent governed invocations.

## 8. Submit the first invocation: check health

Create `health-invocation.json`:

```json
{
  "schemaVersion": "synentra.invocation.v2",
  "operationId": "demo.check_health",
  "bindingId": "demo-health-http",
  "arguments": {},
  "context": {
    "declaredPurpose": "Check the availability of the mock target"
  }
}
```

Submit the invocation:

```bash
curl --fail-with-body -X POST \
  http://localhost:7080/v2/invocations \
  -H "Authorization: Bearer $AGENT_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: 019aef2c-7f21-7b48-ae21-6a3c51e12f09" \
  --data-binary @health-invocation.json
```

Synentra processes the request through its governance pipeline:

1. Authenticates the agent.
2. Resolves the agent identity and security scope.
3. Resolves the operation and binding.
4. Validates the invocation arguments.
5. Evaluates the applicable policy.
6. Admits the invocation if all required checks succeed.
7. Dispatches the HTTP request to the mock target.

The upstream request is:

```http
GET http://mock-target:8200/health
```

The mock target returns:

```json
{
  "status": "healthy"
}
```

The invocation response includes the invocation's decision and execution information. Save the returned invocation ID for inspection.

## 9. Submit the second invocation: request an action

The next operation is a mutation and requires review.

Create `action-invocation.json`:

```json
{
  "schemaVersion": "synentra.invocation.v2",
  "operationId": "demo.submit_action",
  "bindingId": "demo-action-http",
  "arguments": {
    "message": "This action requires human approval."
  },
  "context": {
    "declaredPurpose": "Demonstrate a reviewed operation"
  }
}
```

Submit it:

```bash
curl --fail-with-body -X POST \
  http://localhost:7080/v2/invocations \
  -H "Authorization: Bearer $AGENT_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: 019aef2c-7f21-7b48-ae21-6a3c51e12f09" \
  --data-binary @action-invocation.json
```

The operation matches the `demo-action-policy` rule:

```yaml
effect: review
```

Synentra should create a review requirement instead of immediately dispatching the HTTP request.

Save the invocation ID and approval ID returned by the response, if present.

## 10. Review the pending operation

The reviewer uses a separate identity.

List pending approvals:

```bash
curl --fail-with-body \
  http://localhost:7080/v2/approvals \
  -H "Authorization: Bearer $REVIEWER_TOKEN"
```

Inspect the approval record and identify its approval ID.

Approve the operation:

```bash
curl --fail-with-body -X POST \
  http://localhost:7080/v2/approvals/<APPROVAL_ID>/approve \
  -H "Authorization: Bearer $REVIEWER_TOKEN"
```

Replace `<APPROVAL_ID>` with the actual approval ID.

Approval is bound to the reviewed invocation. It does not grant the agent general permission to perform other mutations.

The invocation is revalidated as part of the approval and resume workflow. The action can proceed only if the required checks still pass.

## 11. Inspect the invocation and execution

Retrieve the invocation:

```bash
curl --fail-with-body \
  http://localhost:7080/v2/invocations/<INVOCATION_ID> \
  -H "Authorization: Bearer $ADMIN_TOKEN"
  -H "Idempotency-Key: 019aef2c-7f21-7b48-ae21-6a3c51e12f09" \
```

Retrieve the execution record when an execution ID is available:

```bash
curl --fail-with-body \
  http://localhost:7080/v2/executions/<EXECUTION_ID> \
  -H "Authorization: Bearer $ADMIN_TOKEN"
  -H "Idempotency-Key: 019aef2c-7f21-7b48-ae21-6a3c51e12f09" \
```

Replace the placeholders with IDs returned by Synentra.

You can also inspect audit records:

```bash
curl --fail-with-body \
  "http://localhost:7080/v2/audits" \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

These records help distinguish the governance decision from the execution result.

A policy Allow or an approved Review does not, by itself, prove that the upstream operation completed successfully.

## 12. Expected results

| Scenario | Expected governance outcome |
|---|---|
| `agent` calls `demo.check_health` | Allow |
| `agent` calls `demo.submit_action` | Review |
| An unmatched agent calls either operation | Deny by default |

The actual execution result also depends on authentication, target connectivity, admission, and the remaining configured governance checks.

## 13. Troubleshooting

### The manifest is rejected

Check that the manifest uses:

```yaml
apiVersion: synentra.io/v2alpha2
```

Check that every referenced adapter, operation, binding, and policy is registered and valid.

### Synentra cannot reach the mock target

Use the Docker service name:

```text
http://mock-target:8200
```

Do not use `localhost` from inside Synentra.

Also check the outbound HTTP destination configuration and ensure the local target is permitted.

### The agent is denied unexpectedly

The example maps `AgentId` to the JWT `sub` claim.

Check that the policy's `agentIds` value exactly matches the authenticated subject resolved by Synentra.

A Keycloak username is not necessarily the same as the `sub` value.

### The HTTP OIDC authority is rejected

The local Docker guide documents that the current OIDC resolver requires HTTPS.

Use HTTPS for Keycloak or apply the documented development-only resolver change before expecting token validation to work.

### The action does not execute immediately

This is expected. `demo.submit_action` uses a Review policy. An authorized reviewer must approve the pending operation before it can proceed.

## 14. Clean up

When you finish, stop the Docker environment using the instructions in [Run Synentra with Docker](./run-synentra-with-docker).

For example:

```bash
docker compose down
```

## What you have learned

You have registered an HTTP target and defined two governed operations through a YAML GovernanceBundle.

You have demonstrated that:

- Agents authenticate through the configured identity provider.
- Operations are registered independently of their upstream HTTP endpoints.
- Bindings map canonical operations to target requests.
- Policies determine whether an operation is allowed, reviewed, or denied.
- Human approval is bound to a specific invocation.
- Synentra governs the request before dispatching it to the upstream target.

**This is the basic Synentra integration pattern: register a target, define its operations, bind those operations to the target, and govern every invocation before execution.**
