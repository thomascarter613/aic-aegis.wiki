High-level system architecture for **AIC Aegis**.

AIC Aegis is the **AIC AI Reliability Control Plane**: a governed runtime layer for making AI systems safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

---

## Purpose

This page explains the overall architecture of Aegis.

Aegis is designed to govern AI work across:

- agent runtime,
- memory,
- tools,
- policy,
- approvals,
- evidence,
- evaluations,
- feedback,
- and business outcomes.

The architecture should make every governed AI run identifiable, policy-aware, tool-safe, evidence-backed, evaluated, and connected to business value.

---

## Architecture Statement

Aegis is a:

> Clean Architecture, domain-driven, event-rich, selectively CQRS, policy-enforced, evidence-first, headless, API-first, local-first, cloud-native-capable, enterprise-governance-grade AI Reliability Control Plane for provable AI work.

---

## Core Rule

The most important architectural rule is:

> **The model proposes; the platform disposes.**

The model may:

- summarize,
- classify,
- recommend,
- draft,
- reason,
- and propose actions.

The platform must:

- authorize,
- deny,
- escalate,
- execute,
- record,
- evaluate,
- and prove what happened.

---

## High-Level System Context

Aegis sits between users, applications, agents, models, memory, tools, policies, evaluators, evidence consumers, and business systems.

```text
Users / Apps / SDKs / Admin UI
        |
        v
Aegis API / Gateway
        |
        v
Aegis Runtime / AgentOps Kernel
        |
        +--> Memory Plane
        +--> Policy and Safety Plane
        +--> Tool Governance Plane
        +--> Evidence and Audit Plane
        +--> Evaluation Plane
        +--> Feedback Plane
        +--> Outcome Plane
        |
        v
Data, Events, Telemetry, Evidence, and Audit Records
````

Aegis does not need to own every external tool or model.

Aegis owns governance of the AI work.

---

## Seven Core Planes

| Plane                               | Purpose                                                    |
| ----------------------------------- | ---------------------------------------------------------- |
| Agent Runtime Plane                 | Creates and executes governed AI runs                      |
| Memory Plane                        | Governs what AI remembers, retrieves, corrects, and admits |
| Tool Governance Plane               | Brokers and governs tool execution                         |
| Policy and Safety Plane             | Enforces runtime policy decisions                          |
| Evaluation Plane                    | Scores behavior and protects promotion                     |
| Evidence and Audit Plane            | Produces proof of what happened                            |
| Learning and Business Outcome Plane | Converts feedback into improvement and measurable value    |

---

## Recommended MVP Physical Shape

The MVP should begin as a modular local-first system.

```text
apps/
  admin-ui/
  demo-console/

services/
  aegis-api/
  aegis-worker/

packages/
  core/
  schemas/
  adapters/
  sdk-ts/
  sdk-python/
  policy-packs/
  tool-packs/
  eval-packs/
  prompt-packs/

db/
  migrations/

infra/
  docker/
  postgres/
  redis/
  opa/
  otel/
```

Not every logical plane should become a physical microservice in the MVP.

Start modular.

Split later only when necessary.

---

## Clean Architecture Layers

Aegis should follow Clean Architecture.

```text
External Interfaces
  Admin UI, Demo Console, REST API, SDKs, Webhooks, CLI

Interface Adapters
  Controllers, Presenters, Repositories, Provider Adapters,
  OPA Adapter, Tool Adapters, Model Adapters, Storage Adapters

Application Layer
  Commands, Queries, Use Cases, Ports, Application Services

Domain Core
  Run, RunEnvelope, RunEvent, MemoryCandidate, MemoryRecord,
  ToolManifest, ToolProposal, ToolCall, PolicyDecision,
  EvidencePack, EvalResult, FeedbackRecord, BusinessOutcome
```

Dependency rule:

```text
Interfaces and infrastructure depend inward.
The domain core does not depend outward.
```

---

## Core Runtime Loop

The canonical Aegis runtime loop is:

```text
request
  -> create run envelope
  -> record run.created
  -> retrieve governed memory when applicable
  -> check policy
  -> call model or mock model
  -> receive model output and tool proposals
  -> broker tool proposals
  -> allow, deny, or require approval
  -> execute safe actions or pause risky actions
  -> generate evidence pack
  -> run eval
  -> capture feedback
  -> propose/admit memory if applicable
  -> record business outcome
  -> complete run
```

This loop is the product.

---

## First Golden Workflow

The first canonical workflow is:

> **Governed Sales/Ops Assistant**

It should demonstrate that:

1. AI can analyze a synthetic customer conversation.
2. AI can produce useful recommendations.
3. AI can propose tool actions.
4. Aegis can allow safe work.
5. Aegis can block or approval-gate risky work.
6. Aegis can explain why.
7. Aegis can produce evidence.
8. Aegis can record business value.

---

## Data Architecture Summary

PostgreSQL is the canonical truth layer for MVP and v1.

pgvector may support semantic retrieval.

Rule:

> Postgres stores truth. Vectors help find truth.

Core data groups include:

* tenants,
* users,
* agents,
* workflows,
* runs,
* run events,
* model calls,
* memories,
* memory candidates,
* tools,
* tool calls,
* policy decisions,
* approvals,
* evidence packs,
* evals,
* feedback,
* business outcomes.

---

## Architecture Success Criteria

Aegis architecture is healthy when:

1. governed runs have identity,
2. tool calls are brokered,
3. memory writes are admitted,
4. policy executes at runtime,
5. evidence is generated,
6. failures become events,
7. evals protect promotion,
8. outcomes are recorded,
9. the domain core remains infrastructure-free,
10. and the MVP can run locally.

---

## North Star

Aegis does not merely run AI agents.

Aegis governs AI work.
