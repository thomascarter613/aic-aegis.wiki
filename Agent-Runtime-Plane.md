Run lifecycle, orchestration, state transitions, and model call coordination for **AIC Aegis**.

AIC Aegis is the **AIC AI Reliability Control Plane**: a governed runtime layer for making AI systems safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

---

## Purpose

The **Agent Runtime Plane** is responsible for creating, coordinating, and completing governed AI runs.

It is the execution spine of Aegis.

It does not replace the AI model, agent, policy engine, tool system, memory store, or evidence system.

Instead, it coordinates them inside a governed runtime loop.

---

## Core Responsibility

The Agent Runtime Plane owns the lifecycle of a governed run.

A governed run should include:

* identity,
* traceability,
* workflow context,
* agent context,
* model calls,
* tool proposals,
* policy decisions,
* approvals,
* evidence,
* evals,
* feedback,
* and business outcomes.

---

## Core Rule

The Agent Runtime Plane enforces the core Aegis rule:

> **The model proposes; the platform disposes.**

The runtime allows the model to propose outputs and actions, but the platform decides what happens next.

---

## What the Runtime Owns

The Agent Runtime Plane owns:

* run creation,
* run state transitions,
* run envelope creation,
* trace identity,
* event sequencing,
* model call coordination,
* tool proposal routing,
* error handling,
* retries where appropriate,
* coordination with policy,
* coordination with evidence,
* coordination with evals,
* coordination with feedback,
* coordination with outcomes.

---

## What the Runtime Does Not Own

The Agent Runtime Plane does not own:

* policy rules,
* tool execution internals,
* memory admission rules,
* eval scoring logic,
* evidence rendering internals,
* business outcome calculations,
* model provider internals,
* external business system internals.

Those responsibilities belong to their respective planes or adapters.

---

## Run Identity

Every governed run must include:

| Field       | Purpose                                                      |
| ----------- | ------------------------------------------------------------ |
| `tenant_id` | Tenant or organization scope                                 |
| `agent_id`  | Agent or workflow actor                                      |
| `run_id`    | Unique governed run identifier                               |
| `trace_id`  | Trace across runtime, tools, policy, evidence, and telemetry |

Aegis Law:

> No AI action without identity.

---

## Run Envelope

The runtime creates the **Run Envelope**.

The Run Envelope is the structured container for a governed AI run.

It should connect:

* request metadata,
* tenant identity,
* agent identity,
* workflow identity,
* trace identity,
* input references,
* memory references,
* model call references,
* tool proposal references,
* policy decision references,
* approval references,
* output references,
* evidence references,
* eval references,
* feedback references,
* outcome references.

---

## Run States

Initial run states may include:

| State                  | Meaning                                             |
| ---------------------- | --------------------------------------------------- |
| `created`              | Run has been created but not started                |
| `running`              | Run is actively executing                           |
| `waiting_for_approval` | Run is paused until approval decision               |
| `blocked`              | Run cannot proceed due to policy or safety decision |
| `completed`            | Run completed successfully                          |
| `failed`               | Run failed                                          |
| `cancelled`            | Run was cancelled                                   |

---

## Core Runtime Loop

The canonical runtime loop is:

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

## Runtime Events

The runtime should record important activity as events.

Examples:

* `run.created`,
* `run.started`,
* `model.call_requested`,
* `model.call_completed`,
* `tool.proposed`,
* `policy.decided`,
* `approval.requested`,
* `tool.denied`,
* `tool.executed`,
* `evidence.generated`,
* `eval.completed`,
* `feedback.recorded`,
* `outcome.recorded`,
* `run.completed`,
* `run.failed`.

Aegis Law:

> No silent failure.

---

## Model Call Coordination

The runtime may call a model or mock model through a `ModelProviderPort`.

The runtime should record:

* model provider,
* model name,
* prompt or prompt reference,
* input reference,
* output reference,
* timestamp,
* token usage if available,
* cost if available,
* latency if available,
* trace ID.

For MVP, a mock model provider is acceptable and preferred for deterministic local demos.

---

## Tool Proposal Routing

The runtime should not execute model-proposed tools directly.

Correct flow:

```text
model output
  -> tool proposal
  -> runtime receives proposal
  -> runtime routes to Tool Broker
  -> Tool Broker requests policy decision
  -> allow, deny, or require approval
```

Incorrect flow:

```text
model output
  -> direct tool execution
```

---

## Failure Handling

Failures must become events.

Examples:

* model call failed,
* invalid tool proposal,
* policy unavailable,
* tool execution failed,
* evidence generation failed,
* eval failed,
* run timed out.

Failures should be visible in the run timeline and Evidence Pack.

---

## MVP-A Runtime Scope

MVP-A should implement:

1. create run,
2. create Run Envelope,
3. attach tenant, agent, run, and trace identity,
4. append run events,
5. call mock model,
6. receive tool proposal,
7. route proposal to Tool Broker,
8. record policy decision,
9. block or approval-gate high-risk action,
10. generate Evidence Pack,
11. complete or fail run,
12. show run timeline.

---

## MVP-B Runtime Scope

MVP-B should add:

1. governed memory retrieval,
2. memory candidate proposal,
3. feedback capture,
4. eval runner coordination,
5. business outcome recording,
6. richer Evidence Pack references.

---

## Runtime Fitness Checks

The Agent Runtime Plane is healthy when:

1. every run has required identity,
2. every major state change emits an event,
3. every model call is recorded,
4. every tool proposal goes through the Tool Broker,
5. every sensitive action receives a policy decision,
6. every failure is visible,
7. every completed governed run has evidence,
8. every business value claim links to an outcome record.

---

## North Star

The Agent Runtime Plane exists to make AI execution governable, traceable, explainable, and provable.
