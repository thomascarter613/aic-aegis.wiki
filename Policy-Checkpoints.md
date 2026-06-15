Policy Checkpoints are the locations where Aegis should ask whether an action is allowed.

---

## Checkpoint Overview

| Checkpoint      | Purpose                                      |
| --------------- | -------------------------------------------- |
| Gateway         | Validate incoming request and tenant context |
| Runtime         | Govern workflow execution                    |
| Memory          | Govern retrieval and admission               |
| Tool Broker     | Govern tool proposal and execution           |
| Output Release  | Govern what leaves the system                |
| Evidence Export | Govern what evidence may be shared           |

---

## Gateway Checkpoint

The gateway should verify:

* tenant identity,
* user identity,
* request shape,
* permissions,
* data classification where possible.

---

## Runtime Checkpoint

The runtime should check policy before sensitive orchestration steps, including model calls, tool routing, output release, or evidence generation.

---

## Memory Checkpoint

Memory policy should govern:

* retrieval,
* prompt inclusion,
* memory candidate creation,
* durable memory admission,
* correction,
* expiration,
* export.

---

## Tool Broker Checkpoint

The Tool Broker should request policy decisions for all sensitive tool proposals.

High-risk tools must be denied or approval-gated.

---

## Evidence Export Checkpoint

Evidence export may require redaction, sanitization, approval, or denial.

---

## MVP Scope

MVP-A should implement the Tool Broker checkpoint first.

MVP-B should add memory and evidence policy checkpoints.

---

## North Star

Policy Checkpoints prevent AI work from bypassing governance at sensitive boundaries.
