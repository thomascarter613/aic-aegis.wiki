Boundary design and dependency rules for **AIC Aegis**.

---

## Purpose

Ports and Adapters keep the Aegis domain independent from external systems.

Aegis must integrate with models, tools, databases, policy engines, telemetry, and business systems.

But those integrations should not define the domain core.

---

## Core Idea

A port is an interface.

An adapter is an implementation.

The application defines what it needs.

Infrastructure provides the implementation.

```text
Application / Domain
  defines ports

Infrastructure
  implements adapters
```

---

## Why Aegis Needs Ports and Adapters

Aegis will interact with many external systems:

* model providers,
* Postgres,
* pgvector,
* Redis,
* OPA,
* OpenTelemetry,
* CRM tools,
* email tools,
* storage systems,
* future MCP servers,
* future SDKs,
* future cloud services.

Ports and Adapters prevent those systems from leaking into the domain core.

---

## Common Ports

| Port                     | Purpose                            |
| ------------------------ | ---------------------------------- |
| `RunRepositoryPort`      | Persist and retrieve runs          |
| `RunEventRepositoryPort` | Append and query run events        |
| `ModelProviderPort`      | Call model or mock model           |
| `PolicyDecisionPort`     | Request runtime policy decisions   |
| `ToolExecutionPort`      | Execute approved tool calls        |
| `ToolRegistryPort`       | Resolve tool manifests             |
| `MemoryRepositoryPort`   | Store and retrieve governed memory |
| `MemorySearchPort`       | Search memory/context              |
| `EvidenceStorePort`      | Store Evidence Packs               |
| `EvalRunnerPort`         | Run eval cases                     |
| `OutcomeRepositoryPort`  | Store outcome records              |
| `TelemetryPort`          | Emit traces, metrics, logs         |

---

## Common Adapters

| Adapter                      | Implements                |
| ---------------------------- | ------------------------- |
| `PostgresRunRepository`      | `RunRepositoryPort`       |
| `PostgresRunEventRepository` | `RunEventRepositoryPort`  |
| `MockModelProvider`          | `ModelProviderPort`       |
| `OpenAIModelProvider`        | `ModelProviderPort` later |
| `MockPolicyAdapter`          | `PolicyDecisionPort`      |
| `OpaPolicyAdapter`           | `PolicyDecisionPort`      |
| `SyntheticToolAdapter`       | `ToolExecutionPort`       |
| `PostgresMemoryRepository`   | `MemoryRepositoryPort`    |
| `PgVectorMemorySearch`       | `MemorySearchPort`        |
| `JsonEvidenceStore`          | `EvidenceStorePort`       |
| `BasicEvalRunner`            | `EvalRunnerPort`          |
| `OpenTelemetryAdapter`       | `TelemetryPort` later     |

---

## Boundary Rules

1. Domain core defines concepts.
2. Application layer defines use cases and ports.
3. Infrastructure implements adapters.
4. Adapters may use provider SDKs.
5. Domain must not import adapter code.
6. Domain must not depend on provider-specific types.
7. Tests should be able to use mock adapters.
8. MVP should prefer mock adapters before risky real integrations.

---

## Tool Adapter Rule

Models and agents do not execute tool adapters directly.

Correct flow:

```text
Model Output
  -> Tool Proposal
  -> Tool Broker
  -> Policy Decision
  -> Approval if required
  -> Tool Adapter Execution
  -> Tool Result Filtering
  -> Event Recording
  -> Evidence Reference
```

Incorrect flow:

```text
Model Output
  -> Direct Tool Execution
```

---

## Policy Adapter Rule

Aegis may use OPA/Rego, mock policy, or a future policy engine.

The domain should know only about policy decisions, not OPA internals.

Correct:

```text
Application
  -> PolicyDecisionPort
  -> OpaPolicyAdapter
```

Incorrect:

```text
Domain Entity
  -> imports OPA SDK
```

---

## Model Adapter Rule

Aegis should support mock model providers for local deterministic testing.

A real provider can come later.

Correct:

```text
Application
  -> ModelProviderPort
  -> MockModelProvider / OpenAIModelProvider / LocalModelProvider
```

The domain should not depend on any model SDK.

---

## Memory Adapter Rule

Postgres stores truth.

pgvector helps find truth.

Memory adapters should preserve:

* tenant scope,
* provenance,
* confidence,
* sensitivity,
* lifecycle status,
* evidence references.

---

## MVP Adapter Set

MVP-A should include:

1. mock model provider,
2. synthetic tool adapter,
3. mock policy adapter or simple OPA adapter,
4. local evidence store,
5. run event repository,
6. run repository.

MVP-B should add:

1. memory repository,
2. memory search adapter,
3. feedback repository,
4. outcome repository,
5. basic eval runner.

---

## Testing Benefits

Ports and Adapters allow tests to verify core behavior without external dependencies.

Tests can use:

* in-memory repository,
* mock model provider,
* mock policy adapter,
* synthetic tool adapter,
* fake evidence store.

This helps keep the MVP local-first and reliable.

---

## North Star

Ports and Adapters protect Aegis from vendor lock-in and infrastructure leakage while preserving strong governance boundaries.
