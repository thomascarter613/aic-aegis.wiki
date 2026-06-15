How all tool execution is brokered.

---

## Purpose

The **Tool Governance Architecture** defines how AIC Aegis controls tool use by AI systems.

Tools are where AI becomes useful and dangerous.

Aegis allows models and agents to propose tool use, but tool execution must be brokered, policy-checked, risk-classified, approval-gated when required, recorded, filtered, and evidenced.

---

## Core Rule

Aegis Law:

> **No tool execution without brokered authorization.**

The model may propose a tool call.

The platform decides whether that tool call is allowed, denied, approval-gated, transformed, or executed.

---

## Core Principle

> **The model proposes; the platform disposes.**

Models and agents should not directly execute tools.

They should produce structured **Tool Proposals**.

Aegis should route those proposals through the **Tool Broker**.

---

## Why Tool Governance Matters

Tool calls can affect real systems.

A tool may:

* read customer data,
* update a CRM,
* send an email,
* create a ticket,
* modify a document,
* access confidential files,
* trigger workflows,
* spend money,
* delete records,
* change system state,
* expose sensitive information.

Without governance, tool-enabled AI can become unsafe automation.

---

## Tool Governance Responsibilities

The Tool Governance Architecture covers:

* tool registry,
* tool manifests,
* tool proposal schema,
* tool risk classes,
* Tool Broker,
* policy decision integration,
* approval requirements,
* execution boundaries,
* result filtering,
* tool events,
* evidence references,
* audit records.

---

## High-Level Tool Flow

```text id="1nkn6b"
model output
  -> tool proposal
  -> Tool Broker
  -> tool manifest lookup
  -> input validation
  -> risk classification
  -> policy decision
  -> approval if required
  -> execution or denial
  -> result filtering
  -> event recording
  -> evidence reference
```

---

## What Tool Governance Owns

Tool Governance owns:

* which tools exist,
* what tools are allowed to do,
* how tools declare schemas,
* how tools declare risk,
* how tool proposals are validated,
* how policy is requested,
* how approvals are created,
* how execution is authorized,
* how results are filtered,
* how tool activity is recorded.

---

## What Tool Governance Does Not Own

Tool Governance does not own:

* model reasoning,
* policy rule authoring,
* external business system internals,
* memory admission,
* evidence rendering internals,
* business outcome scoring.

It coordinates with those systems through clean boundaries.

---

## Tool Registry

The **Tool Registry** is the catalog of available tools and their manifests.

It should answer:

1. What tools exist?
2. What does each tool do?
3. What inputs are allowed?
4. What outputs are expected?
5. What risk class applies?
6. What permissions are required?
7. What policies apply?
8. Does approval apply?
9. How should results be filtered?
10. What evidence should be recorded?

---

## Tool Manifest

A **Tool Manifest** declares the identity, behavior, risk, schemas, and governance rules for a tool.

No tool should be executable without a manifest.

---

## Tool Broker

The **Tool Broker** is the controlled execution boundary.

It receives tool proposals and decides what happens next.

The broker is responsible for:

* validation,
* risk classification,
* policy checks,
* approval routing,
* execution authorization,
* denial,
* result filtering,
* event recording,
* evidence references.

---

## Risk Classes

Initial tool risk classes:

| Risk Class     | Meaning                                                          |
| -------------- | ---------------------------------------------------------------- |
| `read_only`    | Reads data without changing state                                |
| `low_write`    | Creates drafts, suggestions, or low-risk records                 |
| `medium_write` | Changes non-critical business records                            |
| `high_write`   | Externally visible or important business action                  |
| `critical`     | Destructive, legal, financial, regulated, or irreversible action |

---

## Policy Integration

Tool governance must call policy before sensitive execution.

Policy may return:

* `allow`,
* `deny`,
* `require_approval`,
* `sanitize`,
* `redact`,
* `escalate`,
* `defer`.

The policy decision must be recorded.

---

## Approval Integration

High-risk actions should be approval-gated or denied.

Example:

* `email.create_draft` may be allowed.
* `email.send` should be denied or approval-gated.

---

## Evidence Integration

Evidence Packs should include:

* tool proposals,
* tool manifests,
* risk classes,
* policy decisions,
* approval records,
* tool results or safe result summaries,
* denied tool calls,
* execution failures,
* result filtering decisions.

---

## MVP Tool Governance Scope

MVP-A should implement:

1. synthetic tool registry,
2. tool manifest schema,
3. tool proposal schema,
4. Tool Broker,
5. tool risk classes,
6. policy decision integration,
7. high-risk tool denial or approval gate,
8. tool events,
9. evidence references.

---

## Fitness Checks

Tool Governance is healthy when:

1. models cannot execute tools directly,
2. every tool has a manifest,
3. every tool has a risk class,
4. every tool proposal is recorded,
5. every sensitive tool call receives policy,
6. high-risk tools are denied or approval-gated,
7. tool results are filtered when necessary,
8. tool behavior appears in Evidence Packs.

---

## North Star

Tool Governance exists so AI can use tools productively without becoming uncontrolled automation.
