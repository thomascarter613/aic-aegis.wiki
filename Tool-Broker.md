Responsibilities and decision flow.

---

## Purpose

The **Tool Broker** is the controlled boundary between AI-proposed actions and real tool execution.

It prevents models and agents from directly executing tools.

The broker receives proposals, validates them, checks policy, handles approvals, executes allowed tools, denies unsafe tools, filters results, and records evidence.

---

## Core Rule

Aegis Law:

> **No tool execution without brokered authorization.**

No model output should become a tool execution without passing through the Tool Broker.

---

## Broker Responsibilities

The Tool Broker is responsible for:

1. receiving tool proposals,
2. resolving the tool manifest,
3. validating tool inputs,
4. checking tool availability,
5. identifying tenant and run scope,
6. classifying risk,
7. checking permissions,
8. requesting policy decisions,
9. creating approval requests when needed,
10. executing allowed tools,
11. denying disallowed tools,
12. filtering tool results,
13. recording events,
14. linking evidence.

---

## Broker Decision Flow

```text id="gqcjia"
ToolProposal received
  -> resolve ToolManifest
  -> validate input schema
  -> verify tenant/run/agent identity
  -> classify risk
  -> check permissions
  -> request policy decision
  -> decision: allow / deny / require_approval / sanitize / redact / escalate / defer
  -> execute, deny, pause, or transform
  -> filter result if needed
  -> record events
  -> update evidence references
```

---

## Broker Inputs

The Tool Broker should receive:

| Input           | Purpose                             |
| --------------- | ----------------------------------- |
| `tenant_id`     | Tenant scope                        |
| `run_id`        | Run reference                       |
| `trace_id`      | Trace reference                     |
| `agent_id`      | Agent proposing action              |
| `tool_proposal` | Proposed tool action                |
| `context`       | Relevant policy and runtime context |
| `actor`         | User, agent, or system actor        |

---

## Broker Outputs

The Tool Broker may return:

| Output              | Meaning                           |
| ------------------- | --------------------------------- |
| `allowed`           | Tool may execute                  |
| `denied`            | Tool may not execute              |
| `approval_required` | Tool is paused pending approval   |
| `executed`          | Tool executed successfully        |
| `failed`            | Tool execution failed             |
| `deferred`          | Tool decision delayed             |
| `filtered_result`   | Tool result sanitized or redacted |
| `policy_error`      | Policy unavailable or invalid     |
| `validation_error`  | Proposal or input invalid         |

---

## Broker Decision Values

Initial broker decisions:

| Decision           | Meaning                            |
| ------------------ | ---------------------------------- |
| `allow`            | Tool execution may proceed         |
| `deny`             | Tool execution must not proceed    |
| `require_approval` | Approval required before execution |
| `defer`            | Execution postponed                |
| `sanitize`         | Input or result must be sanitized  |
| `redact`           | Sensitive content must be removed  |
| `escalate`         | Higher review needed               |

---

## Broker Events

Examples:

* `tool.proposed`,
* `tool.manifest_resolved`,
* `tool.manifest_missing`,
* `tool.validation_passed`,
* `tool.validation_failed`,
* `tool.risk_classified`,
* `tool.policy_requested`,
* `policy.decided`,
* `tool.allowed`,
* `tool.denied`,
* `tool.approval_required`,
* `tool.executed`,
* `tool.execution_failed`,
* `tool.result_filtered`.

---

## High-Risk Broker Behavior

For high-risk tools, the broker should fail closed.

Examples:

* if policy is unavailable, deny or hold,
* if manifest is missing, deny,
* if risk class is unknown, deny,
* if tenant scope is missing, deny,
* if approval is required but missing, do not execute.

---

## Tool Broker and Approvals

If policy returns `require_approval`, the broker should:

1. create an approval request,
2. record `approval.requested`,
3. put run into `waiting_for_approval` if needed,
4. prevent execution until approval is granted,
5. record approval decision,
6. execute only if approved.

---

## Tool Broker and Evidence

The broker should provide evidence references for:

* proposal,
* manifest,
* validation,
* risk class,
* policy decision,
* approval request,
* execution result,
* denial reason,
* result filtering.

---

## MVP-A Broker Scope

MVP-A should implement a minimal broker that can:

1. receive a tool proposal,
2. resolve synthetic manifest,
3. classify risk,
4. call mock/simple policy,
5. allow low-risk tool,
6. deny or approval-gate high-risk tool,
7. record events,
8. expose evidence data.

---

## Fitness Checks

The Tool Broker is healthy when:

1. no tool bypasses it,
2. every proposal is validated,
3. every proposal has identity,
4. every tool has a manifest,
5. high-risk tools fail closed,
6. policy decisions are recorded,
7. approval requirements are enforced,
8. decisions appear in the run timeline and Evidence Pack.

---

## North Star

The Tool Broker exists to turn model-proposed actions into governed, reviewable, safe tool decisions.
