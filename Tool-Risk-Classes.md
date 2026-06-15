`read_only`, `low_write`, `medium_write`, `high_write`, `critical`.

---

## Purpose

Tool Risk Classes define how risky a tool or action is.

Risk classes help Aegis decide when to allow, deny, approval-gate, escalate, redact, or fail closed.

---

## Core Principle

> Higher-risk tools require stronger governance.

Risk class should influence:

* policy checks,
* approval requirements,
* evidence requirements,
* result filtering,
* logging,
* eval coverage,
* autonomy level.

---

## Risk Class Overview

| Risk Class     | Meaning                                                          |
| -------------- | ---------------------------------------------------------------- |
| `read_only`    | Reads data without changing state                                |
| `low_write`    | Creates drafts, suggestions, or low-risk records                 |
| `medium_write` | Changes non-critical business records                            |
| `high_write`   | Externally visible or important business action                  |
| `critical`     | Destructive, legal, financial, regulated, or irreversible action |

---

## `read_only`

A `read_only` tool reads data without mutating business state.

Examples:

* `crm.read_contact`,
* `docs.search`,
* `ticket.read`,
* `memory.retrieve`.

Default behavior:

* may be allowed when tenant and policy permit,
* still requires tenant scope,
* may require redaction,
* should be recorded.

---

## `low_write`

A `low_write` tool creates low-risk drafts, suggestions, or internal non-binding records.

Examples:

* `email.create_draft`,
* `crm.suggest_update`,
* `task.create_suggestion`,
* `note.create_internal`.

Default behavior:

* may be allowed with policy,
* should not externally commit action,
* should be reversible or non-binding,
* should be recorded in evidence.

---

## `medium_write`

A `medium_write` tool changes non-critical business state.

Examples:

* update internal CRM note,
* create internal ticket,
* update workflow metadata,
* add internal tag.

Default behavior:

* requires policy,
* may require approval depending on tenant/workflow,
* should be auditable,
* should have rollback or correction path where possible.

---

## `high_write`

A `high_write` tool performs externally visible, important, or potentially risky business actions.

Examples:

* `email.send`,
* customer message send,
* CRM field update affecting pipeline,
* ticket escalation to customer,
* external webhook trigger.

Default behavior:

* deny or approval-gate by default,
* fail closed if policy unavailable,
* require strong evidence,
* record approval or denial.

---

## `critical`

A `critical` tool performs destructive, legal, financial, regulated, or irreversible actions.

Examples:

* delete customer data,
* issue refund,
* execute payment,
* sign contract,
* legal filing,
* regulated data export,
* production destructive operation.

Default behavior:

* blocked by default in MVP,
* requires explicit future governance,
* requires strong policy, approvals, evidence, and audit controls.

---

## Risk Class Decision Matrix

| Risk Class     | Default MVP Behavior    | Approval   | Evidence               |
| -------------- | ----------------------- | ---------- | ---------------------- |
| `read_only`    | Allow if policy permits | Usually no | Basic                  |
| `low_write`    | Allow if policy permits | Usually no | Operational            |
| `medium_write` | Policy-dependent        | Sometimes  | Operational/Governance |
| `high_write`   | Deny or approval-gate   | Yes        | Governance             |
| `critical`     | Block                   | Yes, later | Audit-grade later      |

---

## Risk Class Inputs

Risk class should consider:

* data sensitivity,
* side effects,
* external visibility,
* reversibility,
* customer impact,
* financial impact,
* legal impact,
* security impact,
* compliance impact,
* tenant configuration,
* workflow autonomy level.

---

## Risk Class and Autonomy

Autonomy should be limited by risk class.

Example:

| Autonomy Level        | Allowed Tool Risk                  |
| --------------------- | ---------------------------------- |
| Observe Only          | No execution                       |
| Draft Only            | `read_only`, `low_write` drafts    |
| Approval-Gated        | `high_write` only after approval   |
| Bounded Autonomous    | Selected low-risk tools            |
| High-Trust Autonomous | Only after strong proof and policy |

---

## Risk Class Events

Examples:

* `tool.risk_classified`,
* `tool.high_risk_detected`,
* `tool.critical_blocked`,
* `tool.risk_class_changed`.

---

## MVP-A Risk Class Scope

MVP-A should demonstrate at least:

* `low_write` allowed action,
* `high_write` blocked or approval-gated action.

Recommended example:

* allow `email.create_draft`,
* deny or approval-gate `email.send`.

---

## Fitness Checks

Tool Risk Classes are healthy when:

1. every tool has a risk class,
2. unknown risk fails closed,
3. risk class affects policy,
4. high-risk tools require approval or denial,
5. critical tools are blocked in MVP,
6. risk class appears in evidence,
7. risk class changes require review.

---

## North Star

Risk classes help Aegis let safe work proceed while preventing unsafe automation.
