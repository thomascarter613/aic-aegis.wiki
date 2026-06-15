Event families and required event fields.

---

## Purpose

Run Events record what happened during a governed AI run.

Aegis is event-rich from day one because governed AI work must be explainable, auditable, and correctable.

Aegis Law:

> **No silent failure.**

---

## What Is a Run Event?

A Run Event is a structured record of something important that happened during a run.

Run Events make it possible to build:

* run timelines,
* Evidence Packs,
* audit trails,
* eval inputs,
* feedback loops,
* outcome records,
* debugging views.

---

## Required Event Fields

Every Run Event should include:

| Field           | Purpose                         |
| --------------- | ------------------------------- |
| `event_id`      | Unique event identifier         |
| `event_type`    | Event name                      |
| `event_version` | Schema version                  |
| `tenant_id`     | Tenant scope                    |
| `run_id`        | Run reference                   |
| `trace_id`      | Trace reference                 |
| `actor`         | User, agent, system, or service |
| `occurred_at`   | Timestamp                       |
| `payload`       | Event-specific data             |

---

## Recommended Event Shape

```json
{
  "event_id": "evt_123",
  "event_type": "tool.proposed",
  "event_version": "1.0",
  "tenant_id": "tenant_abc",
  "run_id": "run_123",
  "trace_id": "trace_xyz",
  "actor": {
    "type": "agent",
    "id": "agent_sales_ops"
  },
  "occurred_at": "2026-06-15T12:01:00Z",
  "payload": {
    "tool_id": "email.send",
    "risk_class": "high_write",
    "summary": "Model proposed sending follow-up email."
  }
}
```

---

## Core Event Families

| Family       | Purpose                             |
| ------------ | ----------------------------------- |
| `run.*`      | Run lifecycle                       |
| `model.*`    | Model call lifecycle                |
| `memory.*`   | Memory retrieval and admission      |
| `tool.*`     | Tool proposal and execution         |
| `policy.*`   | Runtime policy decisions            |
| `approval.*` | Approval lifecycle                  |
| `evidence.*` | Evidence generation and export      |
| `eval.*`     | Evaluation lifecycle                |
| `feedback.*` | Feedback capture and classification |
| `outcome.*`  | Business outcome tracking           |

---

## Run Lifecycle Events

Examples:

* `run.created`,
* `run.started`,
* `run.waiting_for_approval`,
* `run.blocked`,
* `run.completed`,
* `run.failed`,
* `run.cancelled`.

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
* `tool.manifest_resolved`,
* `tool.validation_failed`,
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

## Eval, Feedback, and Outcome Events

Examples:

* `eval.completed`,
* `eval.failed`,
* `feedback.recorded`,
* `feedback.classified`,
* `outcome.recorded`,
* `outcome.verified`,
* `outcome.disputed`.

---

## MVP-A Event Requirements

MVP-A should record at least:

1. `run.created`,
2. `run.started`,
3. `model.call_completed`,
4. `tool.proposed`,
5. `policy.decided`,
6. `tool.denied` or `tool.approval_required` or `tool.allowed`,
7. `evidence.generated`,
8. `run.completed` or `run.failed`.

---

## Event Versioning Rules

1. Events must have versions.
2. Breaking payload changes require a new event version.
3. Additive changes are preferred.
4. Event schemas should be documented.
5. Events should be stable enough for evidence and audit use.

---

## North Star

Run Events exist so Aegis can explain what happened without relying on memory, guesses, or hidden logs.
