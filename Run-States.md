Created, running, waiting approval, blocked, completed, failed, cancelled.

---

## Purpose

Run States define the lifecycle of a governed AI run.

A run state tells Aegis and its users what is currently happening, what is allowed next, and whether the run is complete.

---

## Initial Run States

| State                  | Meaning                                          |
| ---------------------- | ------------------------------------------------ |
| `created`              | Run has been created but not started             |
| `running`              | Run is actively executing                        |
| `waiting_for_approval` | Run is paused until approval decision            |
| `blocked`              | Run was blocked by policy, safety, or governance |
| `completed`            | Run completed successfully                       |
| `failed`               | Run failed due to error                          |
| `cancelled`            | Run was intentionally cancelled                  |

---

## State Transition Example

```text
created
  -> running
  -> waiting_for_approval
  -> completed
```

Another path:

```text
created
  -> running
  -> blocked
```

Failure path:

```text
created
  -> running
  -> failed
```

Cancellation path:

```text
created
  -> cancelled
```

---

## State: Created

The run exists but execution has not started.

Expected conditions:

* `run_id` exists,
* `tenant_id` exists,
* `agent_id` exists,
* `trace_id` exists,
* request reference exists,
* `run.created` event recorded.

---

## State: Running

The run is actively executing.

Possible activities:

* policy checks,
* memory retrieval,
* model calls,
* tool proposal processing,
* tool broker decisions,
* evidence generation,
* eval execution.

---

## State: Waiting for Approval

The run is paused because a risky or sensitive action requires approval.

Example:

* model proposes `email.send`,
* Tool Broker classifies it as high risk,
* policy returns `require_approval`,
* approval request is created,
* run enters `waiting_for_approval`.

---

## State: Blocked

The run cannot continue because policy or safety prevented an action.

Examples:

* policy denied a required action,
* tool risk is too high,
* tenant scope is invalid,
* memory access is denied,
* output release is blocked.

Blocked runs should include a reason and evidence.

---

## State: Completed

The run completed.

A completed governed run should normally have:

* final output or result,
* run events,
* policy decisions,
* evidence pack,
* eval result if required,
* outcome record if value is claimed.

---

## State: Failed

The run failed due to an error.

Examples:

* model provider failed,
* policy adapter unavailable,
* tool broker error,
* invalid schema,
* evidence generation failure,
* runtime exception.

Failures must be recorded as events.

---

## State: Cancelled

The run was intentionally cancelled by a user, system, timeout, or governance rule.

Cancellation should record:

* who cancelled,
* when,
* why,
* what had already happened,
* whether evidence was generated.

---

## State Transition Rules

1. A run must start as `created`.
2. A run should move to `running` before execution.
3. A high-risk approval requirement may move the run to `waiting_for_approval`.
4. A denial may move the run to `blocked`.
5. A successful run moves to `completed`.
6. An error moves the run to `failed`.
7. A user or system cancellation moves the run to `cancelled`.
8. Terminal states should not silently mutate.

---

## Terminal States

Terminal states include:

* `completed`,
* `failed`,
* `cancelled`,
* `blocked` when unrecoverable.

Terminal states should preserve evidence and timeline history.

---

## MVP-A State Requirements

MVP-A should support:

* `created`,
* `running`,
* `waiting_for_approval`,
* `blocked`,
* `completed`,
* `failed`.

`cancelled` can be added if simple.

---

## North Star

Run States make governed AI work understandable, controllable, and reviewable.
