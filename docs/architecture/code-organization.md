---
id: "code-organization"
title: "Code Organization and Extension Boundaries"
sidebar_position: 4
slug: "code-organization"
description: "Code Organization and Extension Boundaries — Synentra v2 documentation."
---

Synentra is organized into projects that separate domain rules, application orchestration, infrastructure integrations, persistence implementations, and the executable host. The boundaries are intended to keep governance behavior independent from transport and provider details.

## Project responsibilities

| Project | Responsibility |
| --- | --- |
| `Synentra.Diagnostics` | Stable diagnostic codes, categories, and exception hierarchy for the Synentra platform. |
| `Synentra.Domain` | Core identity, governance, grants, approvals, execution concepts, invariants, and value objects. |
| `Synentra.Application` | Use-case orchestration, commands, queries, normalization, governance/admission workflows, and application-facing contracts. |
| `Synentra.Infrastructure` | Integrations and runtime implementations such as identity/secret providers, policy engines, transport adapters, networking controls, and workers. |
| `Synentra.Persistence` | Shared persistence abstractions, persistence models, and store contracts/implementations shared by provider projects. |
| `Synentra.Persistence.Sqlite` | SQLite-specific persistence provider implementation and database integration. |
| `Synentra.Persistence.PostgreSql` | PostgreSQL-specific persistence provider implementation and database integration. |
| `Synentra` | Executable host: dependency registration, startup, endpoints, MCP gateway, middleware, and host-level configuration. |

The table describes intended responsibility boundaries. It does not mean that every type in a project is automatically part of its public extension API. Prefer the narrowest existing contract and avoid making internal implementation types public without a compatibility reason.

## Dependency direction

Keep business rules and use-case orchestration independent from concrete infrastructure providers wherever the existing abstractions allow it.

- Domain types should express invariants and domain concepts without depending on HTTP, database-provider, or external SDK types.
- Application workflows should depend on domain concepts and application contracts, not directly on a specific database or remote service implementation.
- Infrastructure projects should implement the contracts needed to connect the application to external systems.
- Persistence provider projects should contain provider-specific behavior rather than leaking SQLite- or PostgreSQL-specific details into domain logic.
- The host should compose the application, infrastructure, and persistence implementations through dependency injection and startup configuration.

Avoid circular project references. If a lower-level project needs a capability currently defined in a higher-level project, consider moving the contract to the appropriate abstraction boundary rather than introducing a reverse dependency.

## Extensibility

Registered contracts provide extension points for capabilities such as:

- ingress and target transport adapters;
- intent providers;
- risk factors and trust evaluation;
- resource resolvers;
- effect resolvers or effect planners;
- outcome verifiers;
- policy engines; and
- obligations or additional governance controls.

An extension contract defines how the runtime invokes a capability; it does not by itself install or activate an implementation. A catalog entry is metadata, not automatic executable-plugin installation. The implementation must be registered with the host, its dependencies must be available, and any referenced extension/version identifiers must match the configured catalog entry.

When adding an extension, document whether it is required or optional, how it is selected, what happens when it is missing, and whether its result is authoritative, advisory, or evidence consumed by another stage.

## Configuration boundaries

Keep deployment configuration, governance configuration, and credential authority separate.

### Deployment configuration

Deployment configuration selects infrastructure providers and configures host/runtime behavior—for example, persistence, identity, secret providers, network controls, worker settings, and observability. It should not be used as a substitute for per-agent governance policy.

### Governance bundles

Governance bundles or manifests define the governed operations, target definitions, bindings, profiles, restrictions, policies, and related governance metadata. Treat a revision as versioned authorization input. Changes to the active revision can invalidate a previously evaluated or approved request before dispatch.

### Credential bindings

Credential-binding records associate an eligible target and operation context with a versioned secret reference and the authority to use it. A binding is not the secret itself. Keep raw secret material in the configured secret provider and resolve it only when required by the execution path.

Never allow untrusted request context to select arbitrary secret references, override the authenticated agent/security scope, or expand target authorization.

## Persistence boundaries

Keep provider-specific concerns inside the persistence provider projects. Shared application/domain code should not need to know whether a record is stored by SQLite or PostgreSQL.

When changing persistence behavior, consider transaction boundaries and consistency across the invocation, authorized snapshot, execution state/claim, audit entry, outbox work, idempotency record, and budget reservations. These records jointly affect whether work is safely admitted and recovered.

Do not assume that two database providers have identical concurrency, locking, migration, or operational characteristics. Test the behavior that the runtime relies on with each supported provider.

## Diagnostics and error handling

Use stable diagnostic codes for conditions that clients and operators may need to classify. Keep diagnostic identity separate from human-readable messages, which can evolve and may contain contextual details.

Distinguish domain rejection from infrastructure failure. For example, a policy denial is not the same category of event as a database outage, unavailable intent provider, adapter timeout, or failed outcome-verification query. Preserve enough structured context to troubleshoot the failure while redacting credentials and sensitive request data.

Avoid swallowing exceptions or converting all failures into a generic deny/allow result. The failure mapping should be explicit at the lifecycle boundary that owns the decision.

## Adding behavior

Define the contract, authority model, failure behavior, and lifecycle stage before implementing a new feature. A new enum member, configuration property, catalog entry, or interface alone is not feature completion.

For a new capability, add tests for:

- the normal successful path;
- missing or unavailable dependencies;
- timeout and cancellation;
- malformed, conflicting, or ambiguous provider results;
- authorization changes between evaluation, admission, and dispatch;
- duplicate or concurrent requests where relevant;
- persistence failure at each important transaction boundary; and
- simulation behavior, including any permitted evidence or audit side effects.

Prefer contract tests for provider implementations and integration tests for workflows that cross persistence, worker, adapter, and host boundaries. Verify both SQLite and PostgreSQL behavior where the feature depends on provider semantics.

See [Contributing](../contributing/development) for the repository workflow and [custom integrations](../integrations/extensions) for integration-specific checks.
