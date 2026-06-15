What Aegis refuses, blocks, or escalates.

---

## Purpose

Safety Boundaries define what Aegis will not allow without controls.

They prevent AI workflows from crossing unacceptable risk lines.

---

## Core Boundaries

Aegis should block or escalate:

* direct model-to-tool execution,
* high-risk actions without approval,
* durable memory writes without admission,
* cross-tenant data access,
* policy-bypassing actions,
* evidence-free governed runs,
* restricted data release,
* unmanifested tool use,
* critical destructive actions.

---

## Refusal, Block, Escalation

| Response      | Meaning                           |
| ------------- | --------------------------------- |
| Refuse        | Aegis will not perform the action |
| Block         | Aegis stops the action            |
| Escalate      | Aegis requires higher review      |
| Approval-Gate | Aegis pauses pending approval     |

---

## MVP Boundary

MVP-A should prove:

* `email.send` does not execute automatically,
* missing policy for high-risk tool fails closed,
* unmanifested tools do not execute,
* policy decisions are recorded.

---

## North Star

Safety Boundaries let Aegis enable useful AI work without surrendering control.
