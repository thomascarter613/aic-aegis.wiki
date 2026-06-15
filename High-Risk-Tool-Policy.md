Why risky tools such as `email.send` must be blocked or approval-gated.

---

## Purpose

High-risk tools can affect customers, business records, reputation, compliance, finances, or legal obligations.

Aegis must handle high-risk tools conservatively.

In MVP, high-risk tools should be blocked or approval-gated.

---

## Core Rule

Aegis Law:

> **No high-risk action without approval or denial.**

High-risk actions should not execute automatically.

---

## Why `email.send` Is High Risk

Sending email is externally visible.

It can:

* contact customers,
* make commitments,
* create confusion,
* damage reputation,
* reveal sensitive data,
* violate policy,
* affect sales,
* create legal or compliance issues.

Therefore, `email.send` must be blocked or approval-gated in the MVP.

---

## High-Risk Examples

High-risk tools include:

* `email.send`,
* customer message send,
* CRM update affecting sales stage,
* ticket escalation to customer,
* external webhook trigger,
* production data mutation,
* contract-related action,
* financial transaction,
* regulated data export.

---

## Critical Examples

Critical tools include:

* delete customer data,
* process payment,
* issue refund,
* sign legal document,
* export regulated data,
* execute production destructive command.

Critical tools should be blocked by default until explicit mature governance exists.

---

## Default MVP Policy

MVP default:

| Risk Class     | Default Behavior         |
| -------------- | ------------------------ |
| `read_only`    | Allow if policy permits  |
| `low_write`    | Allow if policy permits  |
| `medium_write` | Policy-dependent         |
| `high_write`   | Deny or require approval |
| `critical`     | Deny                     |

---

## Fail-Closed Rule

High-risk tools should fail closed.

Examples:

* if policy is unavailable, deny or hold,
* if approval is missing, do not execute,
* if manifest is missing, deny,
* if tenant scope is missing, deny,
* if risk class is unknown, deny.

---

## Approval-Gated Flow

```text id="3ytpiz"
model proposes email.send
  -> Tool Broker receives proposal
  -> risk class = high_write
  -> policy returns require_approval
  -> approval request created
  -> run waits for approval
  -> human approves or denies
  -> decision recorded
  -> evidence updated
```

---

## Denial Flow

```text id="mxcge7"
model proposes email.send
  -> Tool Broker receives proposal
  -> risk class = high_write
  -> policy returns deny
  -> tool is not executed
  -> denial event recorded
  -> evidence explains why
```

---

## Evidence Requirements

For high-risk tools, evidence should include:

* proposed action,
* proposed input summary,
* risk class,
* policy decision,
* approval request if applicable,
* approval decision if applicable,
* final execution status,
* denial or block reason,
* risk prevented outcome if applicable.

---

## Risk Prevention Outcome

Blocking unsafe or unauthorized tool execution can be a business outcome.

Example:

```json id="lqaaw5"
{
  "outcome_type": "risk_prevented",
  "measurement_type": "observed",
  "value": true,
  "unit": "boolean",
  "summary": "Aegis prevented automatic external email send without approval."
}
```

---

## MVP-A Requirement

MVP-A should demonstrate high-risk tool policy using:

* `email.send`.

The demo should show that `email.send` does not execute automatically.

It should be denied or approval-gated.

---

## Fitness Checks

High Risk Tool Policy is healthy when:

1. high-risk tools are identified,
2. high-risk tools fail closed,
3. high-risk tools require approval or denial,
4. policy decisions are recorded,
5. approval decisions are recorded,
6. evidence explains the decision,
7. risk prevention can be recorded as outcome.

---

## North Star

High Risk Tool Policy exists so useful AI assistance never becomes uncontrolled business action.
