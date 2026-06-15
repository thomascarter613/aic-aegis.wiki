Approval request, decision, escalation, denial, and evidence.

---

## Purpose

Approval Flow defines how Aegis pauses risky AI-proposed actions until a human or authorized system decides what happens next.

Approvals keep humans in control when AI proposes sensitive, external, irreversible, or high-risk work.

---

## Core Rule

Aegis Law:

> **No high-risk action without approval or denial.**

High-risk actions must be approval-gated or denied by default.

---

## When Approval Is Required

Approval may be required when an action:

* sends external communication,
* changes business records,
* accesses sensitive data,
* exports evidence,
* mutates durable memory,
* affects customers,
* has legal or financial impact,
* is high-risk or critical,
* policy returns `require_approval`.

---

## Approval Flow

```text
model proposes action
  -> Tool Broker receives proposal
  -> risk class is evaluated
  -> policy decision is requested
  -> policy returns require_approval
  -> approval request is created
  -> run enters waiting_for_approval
  -> human approves or denies
  -> decision is recorded
  -> evidence is updated
  -> runtime continues or blocks action
```

---

## Approval Request

An Approval Request should include:

| Field                 | Purpose                                       |
| --------------------- | --------------------------------------------- |
| `approval_request_id` | Unique approval request                       |
| `tenant_id`           | Tenant scope                                  |
| `run_id`              | Related governed run                          |
| `trace_id`            | Trace reference                               |
| `tool_proposal_id`    | Proposed tool action                          |
| `risk_class`          | Risk level                                    |
| `policy_decision_id`  | Policy decision requiring approval            |
| `reason`              | Why approval is required                      |
| `requested_by`        | Actor that requested approval                 |
| `approver_id`         | Assigned approver if known                    |
| `status`              | Pending, approved, denied, expired, escalated |
| `created_at`          | Timestamp                                     |
| `decided_at`          | Decision timestamp                            |

---

## Approval Decision

An Approval Decision should include:

| Field                  | Purpose                    |
| ---------------------- | -------------------------- |
| `approval_decision_id` | Unique decision            |
| `approval_request_id`  | Request reference          |
| `decision`             | Approved or denied         |
| `decided_by`           | Human or authorized system |
| `reason`               | Explanation                |
| `conditions`           | Optional constraints       |
| `decided_at`           | Timestamp                  |

---

## Approval Statuses

Initial statuses:

| Status      | Meaning                     |
| ----------- | --------------------------- |
| `pending`   | Waiting for decision        |
| `approved`  | Action may proceed          |
| `denied`    | Action must not proceed     |
| `expired`   | Approval window expired     |
| `escalated` | Escalated for higher review |
| `cancelled` | Request cancelled           |

---

## Denial

A denial should stop the proposed action.

Denials should be recorded in:

* run events,
* approval records,
* evidence packs,
* run timeline.

Denial is not failure.

Denial may be successful governance.

---

## Escalation

Escalation may happen when:

* risk is critical,
* approver is unavailable,
* policy requires higher authority,
* sensitive data is involved,
* prior approval expired,
* approval is disputed.

---

## Approval Evidence

Evidence should show:

* what action was proposed,
* why it required approval,
* who approved or denied,
* when the decision happened,
* what policy applied,
* what happened after the decision.

---

## MVP-A Approval Scope

MVP-A should support one approval-gated high-risk action.

Recommended example:

* `email.send`

MVP-A may either:

1. block `email.send`, or
2. create an approval request and pause the run.

Both are acceptable for early proof.

---

## Fitness Checks

Approval Flow is healthy when:

1. high-risk actions do not execute automatically,
2. approval requests include policy reasons,
3. approval decisions are recorded,
4. denials are respected,
5. approvals appear in Evidence Packs,
6. approval state appears in Run Timeline,
7. expired approvals do not silently execute.

---

## North Star

Approval Flow exists to let AI propose useful work while humans retain control over risky actions.
