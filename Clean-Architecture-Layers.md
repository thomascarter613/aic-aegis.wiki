Domain core, application layer, adapters, and external interfaces for **AIC Aegis**.

---

## Purpose

Clean Architecture keeps Aegis stable as tools, model providers, databases, policy engines, UIs, and deployment environments change.

The architecture should protect the core Aegis domain from infrastructure churn.

---

## Dependency Rule

The dependency rule is:

> Dependencies point inward.

Outer layers may depend on inner layers.

Inner layers must not depend on outer layers.

```text
External Interfaces
        |
        v
Interface Adapters
        |
        v
Application Layer
        |
        v
Domain Core
```

---

## Layer 1: Domain Core

The Domain Core contains the essential Aegis concepts and rules.

Examples:

* Run,
* Run Envelope,
* Run Event,
* Agent,
* Workflow,
* Memory Candidate,
* Memory Record,
* Tool Manifest,
* Tool Proposal,
* Policy Decision,
* Approval Request,
* Evidence Pack,
* Eval Result,
* Feedback Record,
* Business Outcome.

The domain core should contain:

* entities,
* value objects,
* domain services,
* domain events,
* invariants,
* domain errors.

The domain core should not import:

* model SDKs,
* database clients,
* Redis clients,
* OPA internals,
* OpenTelemetry SDKs,
* UI frameworks,
* cloud SDKs.

---

## Layer 2: Application Layer

The Application Layer coordinates use cases.

It contains:

* commands,
* queries,
* handlers,
* ports,
* application services,
* transaction boundaries,
* orchestration logic.

Examples:

* CreateRun,
* StartRun,
* AppendRunEvent,
* ProposeToolCall,
* BrokerToolCall,
* RecordPolicyDecision,
* GenerateEvidencePack,
* RunEvaluation,
* CaptureFeedback,
* RecordBusinessOutcome.

The application layer can depend on the domain core.

It should define ports for external capabilities.

---

## Layer 3: Interface Adapters

Interface Adapters translate between the application and external systems.

Examples:

* HTTP controllers,
* API presenters,
* database repositories,
* model provider adapters,
* tool adapters,
* OPA adapter,
* evidence exporters,
* telemetry adapters.

Adapters should implement application ports.

Adapters may depend on infrastructure libraries.

Adapters must not push infrastructure types into the domain core.

---

## Layer 4: External Interfaces

External Interfaces are how humans, applications, and systems interact with Aegis.

Examples:

* REST API,
* admin UI,
* demo console,
* CLI,
* SDKs,
* webhooks,
* GitHub workflows,
* future hosted dashboard.

External interfaces should not contain domain rules.

They should call application use cases.

---

## Example Dependency Direction

Correct:

```text
HTTP Controller
  -> CreateRunHandler
  -> Run aggregate/domain logic
  -> RunRepositoryPort
  -> PostgresRunRepository adapter
```

Incorrect:

```text
Run entity
  -> imports Postgres client
  -> imports OpenAI SDK
  -> imports OPA SDK
```

---

## Ports

Ports define what the application needs from the outside world.

Examples:

* `RunRepositoryPort`,
* `PolicyDecisionPort`,
* `ModelProviderPort`,
* `ToolExecutionPort`,
* `EvidenceStorePort`,
* `EvalRunnerPort`,
* `TelemetryPort`.

Ports belong inward.

Adapters implement them outward.

---

## Why This Matters

Clean Architecture lets Aegis:

* swap model providers,
* replace storage implementations,
* support mock adapters,
* run locally,
* later deploy to cloud,
* test domain rules without infrastructure,
* avoid vendor lock-in,
* preserve architectural clarity.

---

## MVP Guidance

For MVP, prioritize:

1. domain models,
2. application use cases,
3. ports,
4. mock adapters,
5. local Postgres adapter,
6. minimal API routes,
7. synthetic tool adapters.

Do not let the first implementation become infrastructure-first.

---

## Architecture Rule

Aegis should be able to test its core rules without:

* real model provider,
* real CRM,
* real email system,
* real cloud infrastructure,
* real policy engine.

Mocks and adapters should make this possible.

---

## North Star

Clean Architecture protects the Aegis mission by keeping governance rules independent from infrastructure.
