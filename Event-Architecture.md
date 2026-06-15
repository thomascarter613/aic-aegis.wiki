Run events, domain events, outbox, and projections for **AIC Aegis**.

---

## Purpose

Aegis is event-rich from day one.

Events make AI work explainable, auditable, debuggable, and measurable.

Aegis should record what happened, when it happened, who or what caused it, and how it relates to a governed run.

---

## Core Event Rule

Aegis Law:

> **No silent failure.**

Known failures must become events.

Important state changes must be visible.

---

## MVP Event Strategy

The MVP should begin with:

```text
state tables + run_events table
```

This is simpler than full event sourcing but still provides a useful timeline.

v1 may add:

```text
state tables + domain events + outbox_events + projections
```

Full event sourcing should be deferred until replay or reconstruction requirements justify it.

---

## Core Event Families

Aegis event families include:

* `run.*`,
* `model.*`,
* `memory.*`,
* `tool.*`,
* `policy.*`,
* `approval.*`,
* `evidence.*`,
* `eval.*`,
* `feedback.*`,
* `outcome.*`.

---

## Required Event Fields

Every event should include:

| Field           | Description                           |
| --------------- | ------------------------------------- |
| `event_id`      | Unique event identifier               |
| `event_type`    | Event name                            |
| `event_version` | Event schema version                  |
| `tenant_id`     | Tenant scope                          |
| `run_id`        | Run reference when applicable         |
| `trace_id`      | Trace reference when applicable       |
| `actor`         | User, agent, system, or service actor |
| `occurred_at`   | Timestamp                             |
| `payload`       | Event-specific data                   |

---

## Run Events

Examples:

* `run.created`,
* `run.started`,
* `run.completed`,
* `run.failed`,
* `run.cancelled`,
* `run.waiting_for_approval`.

---

## Model Events

Examples:

* `model.call_requested`,
* `model.call_completed`,
* `model.call_failed`,
* `model.output_received`.

---

## Tool Events

Examples:

* `tool.proposed`,
* `tool.validated`,
* `tool.policy_requested`,
* `tool.allowed`,
* `tool.denied`,
* `tool.approval_required`,
* `tool.executed`,
* `tool.execution_failed`,
* `tool.result_filtered`.

---

## Policy Events

Examples:

* `policy.decision_requested`,
* `policy.decided`,
* `policy.unavailable`,
* `policy.fail_closed`.

---

## Memory Events

Examples:

* `memory.retrieved`,
* `memory.candidate_proposed`,
* `memory.admission_requested`,
* `memory.admitted`,
* `memory.rejected`,
* `memory.corrected`,
* `memory.superseded`,
* `memory.expired`.

---

## Approval Events

Examples:

* `approval.requested`,
* `approval.granted`,
* `approval.denied`,
* `approval.expired`,
* `approval.escalated`.

---

## Evidence Events

Examples:

* `evidence.generation_requested`,
* `evidence.generated`,
* `evidence.incomplete`,
* `evidence.exported`,
* `evidence.redacted`.

---

## Eval Events

Examples:

* `eval.run_requested`,
* `eval.completed`,
* `eval.failed`,
* `eval.regression_detected`.

---

## Feedback Events

Examples:

* `feedback.recorded`,
* `feedback.classified`,
* `feedback.converted_to_eval_case`,
* `feedback.converted_to_memory_candidate`.

---

## Outcome Events

Examples:

* `outcome.recorded`,
* `outcome.verified`,
* `outcome.disputed`,
* `outcome.retracted`.

---

## Event Versioning

Events should be versioned.

Rules:

1. Do not silently change event shape.
2. Additive changes are preferred.
3. Breaking changes require new event version.
4. Consumers should know event version.
5. Event schemas should be documented.

---

## Outbox Pattern

Aegis may later use the outbox pattern to reliably publish events.

MVP may not need distributed event publishing.

v1 may add:

* `outbox_events`,
* event dispatcher,
* projections,
* external integrations,
* asynchronous evidence generation,
* telemetry pipelines.

---

## Projections

Projections are read models built from state and/or events.

Possible projections:

* run timeline,
* evidence summary,
* pending approvals,
* workflow eval summary,
* tool risk summary,
* control coverage,
* outcome dashboard.

---

## MVP-A Event Requirements

MVP-A should record events for:

1. run created,
2. model called,
3. tool proposed,
4. policy decided,
5. tool allowed/denied/approval required,
6. evidence generated,
7. eval completed if available,
8. outcome recorded if available,
9. run completed or failed.

---

## North Star

Events let Aegis explain AI work.

No important AI action should disappear into a black box.
