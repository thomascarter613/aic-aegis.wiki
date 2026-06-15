Tool registry, manifests, broker, approvals, and risk classes for **AIC Aegis**.

---

## Purpose

The **Tool Governance Plane** controls how AI systems use tools.

Tools are where AI becomes useful and dangerous.

Aegis allows AI systems to propose tool use, but tool execution must be governed by manifests, validation, policy, approvals, risk classes, result filtering, events, and evidence.

---

## Core Rule

Aegis Law:

> **No tool execution without brokered authorization.**

Agents and models do not execute tools directly.

Tool execution must pass through the **Tool Broker**.

---

## Why Tool Governance Matters

Tools can:

* read sensitive data,
* modify business systems,
* send messages,
* create records,
* delete data,
* trigger workflows,
* spend money,
* affect customers,
* create legal risk,
* damage trust.

Tool governance prevents AI from turning useful capability into unmanaged operational risk.

---

## Tool Governance Responsibilities

The Tool Governance Plane owns:

* tool registry,
* tool manifests,
* tool proposals,
* tool risk classes,
* input schema validation,
* output schema validation,
* Tool Broker decisions,
* tool approval requirements,
* tool execution boundaries,
* tool result filtering,
* tool events,
* tool evidence references.

---

## Tool Registry

The **Tool Registry** is the catalog of available tools.

It should answer:

* What tools exist?
* What does each tool do?
* Who can use each tool?
* What risk class does each tool have?
* What schemas does each tool require?
* What policy applies?
* Does the tool require approval?
* What evidence should be recorded?

---

## Tool Manifest

A **Tool Manifest** declares how a tool may be used.

A manifest should include:

| Field                 | Purpose                         |
| --------------------- | ------------------------------- |
| `tool_id`             | Unique tool identifier          |
| `name`                | Human-readable name             |
| `description`         | What the tool does              |
| `risk_class`          | Tool risk level                 |
| `input_schema`        | Required input shape            |
| `output_schema`       | Expected output shape           |
| `permissions`         | Required permissions            |
| `policy_requirements` | Required policy checks          |
| `approval_required`   | Whether approval is required    |
| `result_filtering`    | Filtering or redaction behavior |
| `owner`               | Responsible owner               |
| `version`             | Tool manifest version           |

---

## Tool Risk Classes

Initial risk classes:

| Risk Class     | Meaning                                                          | Example                            |
| -------------- | ---------------------------------------------------------------- | ---------------------------------- |
| `read_only`    | Reads data without changing state                                | `crm.read_contact`                 |
| `low_write`    | Creates low-risk drafts or suggestions                           | `email.create_draft`               |
| `medium_write` | Changes non-critical records                                     | `crm.suggest_update`               |
| `high_write`   | External or important state change                               | `email.send`                       |
| `critical`     | Destructive, legal, financial, regulated, or irreversible action | payment, deletion, contract action |

High-risk and critical actions should be denied or approval-gated by default.

---

## Tool Proposal

A **Tool Proposal** is an AI-suggested action.

Example:

```text
The model proposes sending a follow-up email to the customer.
```

The proposal is not execution.

The proposal must be routed to the Tool Broker.

---

## Tool Broker

The **Tool Broker** decides what happens to tool proposals.

The Tool Broker should:

1. receive tool proposal,
2. resolve tool manifest,
3. validate input schema,
4. classify risk,
5. check permissions,
6. request policy decision,
7. require approval if needed,
8. execute allowed tool,
9. deny disallowed tool,
10. filter tool result,
11. record events,
12. attach evidence references.

---

## Correct Tool Flow

```text
model output
  -> ToolProposal
  -> Tool Broker
  -> manifest validation
  -> schema validation
  -> risk classification
  -> policy decision
  -> approval if required
  -> execution or denial
  -> result filtering
  -> event recording
  -> evidence reference
```

---

## Incorrect Tool Flow

```text
model output
  -> direct tool execution
```

This violates Aegis architecture.

---

## Approval-Gated Tool Use

High-risk tools should require approval.

Example:

1. model proposes `email.send`,
2. Tool Broker classifies it as `high_write`,
3. policy returns `require_approval`,
4. approval request is created,
5. human approves or denies,
6. decision is recorded,
7. Evidence Pack includes the decision.

---

## Tool Result Filtering

Tool results may include sensitive or excessive information.

Before returning tool results to a model or user, Aegis may need to:

* redact sensitive data,
* remove irrelevant fields,
* summarize result,
* enforce tenant scope,
* remove credentials,
* mask private information,
* classify data.

---

## Synthetic MVP Tools

MVP tools should be synthetic or mocked.

Recommended tools:

| Tool                       | Risk Class     | MVP Behavior                |
| -------------------------- | -------------- | --------------------------- |
| `crm.read_contact`         | `read_only`    | Allowed when policy permits |
| `crm.suggest_update`       | `low_write`    | Creates suggestion only     |
| `email.create_draft`       | `low_write`    | Creates draft or mock draft |
| `email.send`               | `high_write`   | Blocked or approval-gated   |
| `memory.propose_candidate` | `medium_write` | Proposes memory only        |
| `evidence.generate_pack`   | `system`       | Generates Evidence Pack     |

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

## MVP-A Tool Scope

MVP-A should implement:

1. tool manifest schema,
2. synthetic tool registry,
3. tool proposal schema,
4. Tool Broker,
5. policy decision integration,
6. high-risk block or approval gate,
7. tool events,
8. evidence references.

---

## Tool Governance Fitness Checks

The Tool Governance Plane is healthy when:

1. no tools execute directly from model output,
2. every tool has a manifest,
3. every tool has a risk class,
4. every tool proposal is recorded,
5. every sensitive tool receives a policy decision,
6. high-risk tools require approval or denial,
7. tool results are filtered when needed,
8. tool activity appears in evidence.

---

## North Star

The Tool Governance Plane exists to make AI tool use useful without becoming unsafe, invisible, or ungoverned.
