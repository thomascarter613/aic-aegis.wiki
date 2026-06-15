No silent failure; errors become events.

---

## Purpose

Failure Handling defines how Aegis records, explains, and responds to errors.

Aegis Law:

> **No silent failure.**

A failure that is not recorded cannot be reviewed, corrected, evaluated, or prevented next time.

---

## Failure Principle

Aegis should treat failures as first-class events.

When something goes wrong, Aegis should:

1. record the failure,
2. attach identity,
3. explain the reason,
4. preserve evidence,
5. choose a safe state,
6. allow review,
7. support correction.

---

## Failure Event Shape

A failure event should include:

| Field          | Purpose                      |
| -------------- | ---------------------------- |
| `event_id`     | Unique event identifier      |
| `event_type`   | Failure event type           |
| `tenant_id`    | Tenant scope                 |
| `run_id`       | Run reference                |
| `trace_id`     | Trace reference              |
| `actor`        | Component or actor involved  |
| `failure_code` | Structured error code        |
| `message`      | Human-readable summary       |
| `severity`     | Low, medium, high, critical  |
| `recoverable`  | Whether recovery is possible |
| `occurred_at`  | Timestamp                    |
| `payload`      | Additional safe details      |

---

## Failure Categories

| Category         | Examples                                               |
| ---------------- | ------------------------------------------------------ |
| Runtime Failure  | invalid state, handler error, timeout                  |
| Model Failure    | provider error, malformed output, timeout              |
| Tool Failure     | invalid tool input, execution failed, missing manifest |
| Policy Failure   | policy unavailable, invalid policy response            |
| Memory Failure   | retrieval denied, admission error, stale memory        |
| Evidence Failure | evidence generation failed, incomplete references      |
| Eval Failure     | eval runner failed, rubric missing                     |
| Approval Failure | approval expired, approver unavailable                 |
| Outcome Failure  | outcome could not be recorded                          |

---

## Safe Failure Behavior

Aegis should fail safely.

Examples:

* high-risk action fails closed,
* missing policy blocks risky action,
* invalid tool proposal is denied,
* unavailable memory does not stop safe basic run unless required,
* evidence generation failure creates incomplete-evidence event,
* output release may be blocked if safety cannot be confirmed.

---

## Fail-Closed Actions

High-risk actions should fail closed.

Examples:

* `email.send`,
* destructive updates,
* external customer communication,
* financial actions,
* legal actions,
* restricted data export,
* cross-tenant access.

Fail-closed means the action does not proceed when safety cannot be established.

---

## Failure States

Failures may move a run to:

* `failed`,
* `blocked`,
* `waiting_for_approval`,
* `completed_with_warnings` later,
* `cancelled`.

The state should match the severity and recoverability of the failure.

---

## Incomplete Evidence

If evidence cannot be fully generated, Aegis should record:

* what evidence is missing,
* why it is missing,
* whether the run completed,
* whether review is required.

A governed run should not silently lack evidence.

---

## Failure to Eval Loop

Failures should become eval cases when useful.

Examples:

* model hallucinated a customer fact,
* high-risk tool was not blocked,
* policy decision was missing,
* evidence pack was incomplete,
* memory retrieval violated scope.

---

## MVP-A Failure Handling

MVP-A should handle:

1. invalid request,
2. mock model failure,
3. invalid tool proposal,
4. policy unavailable,
5. high-risk fail-closed,
6. evidence generation failure,
7. run failure event.

---

## Fitness Checks

Failure handling is healthy when:

1. every known failure emits an event,
2. failures include run and trace identity,
3. high-risk failures fail closed,
4. evidence incompleteness is recorded,
5. failures are visible in timeline,
6. failures can become evals or work items.

---

## North Star

Aegis should fail visibly, safely, and correctably.
