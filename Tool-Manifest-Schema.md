How tools declare identity, purpose, inputs, outputs, risk, and permissions.

---

## Purpose

A **Tool Manifest** declares what a tool is, what it does, what inputs and outputs it supports, what risk it carries, and what governance rules apply.

Aegis should not execute tools that do not have manifests.

---

## Core Rule

> No manifest, no execution.

If Aegis cannot identify the tool, validate its inputs, classify its risk, and understand its policy requirements, the tool should not execute.

---

## Tool Manifest Definition

A Tool Manifest is a structured declaration of a tool.

It should answer:

1. What is this tool?
2. What does it do?
3. Who owns it?
4. What inputs does it accept?
5. What outputs does it return?
6. What risk class applies?
7. What permissions are required?
8. What policies apply?
9. Does it require approval?
10. How should results be filtered?
11. What evidence should be recorded?

---

## Required Fields

| Field                  |           Type | Required | Purpose                                                            |
| ---------------------- | -------------: | -------: | ------------------------------------------------------------------ |
| `tool_id`              |         string |      Yes | Unique tool identifier                                             |
| `name`                 |         string |      Yes | Human-readable tool name                                           |
| `description`          |         string |      Yes | What the tool does                                                 |
| `version`              |         string |      Yes | Tool manifest version                                              |
| `risk_class`           |         string |      Yes | `read_only`, `low_write`, `medium_write`, `high_write`, `critical` |
| `input_schema`         |         object |      Yes | Expected input shape                                               |
| `output_schema`        |         object |      Yes | Expected output shape                                              |
| `permissions_required` |          array |      Yes | Permissions needed                                                 |
| `policy_requirements`  |          array |      Yes | Policy checks required                                             |
| `approval_required`    | boolean/string |      Yes | Whether approval is required                                       |
| `owner`                |         string |      Yes | Responsible owner or team                                          |
| `status`               |         string |      Yes | Draft, active, deprecated, retired                                 |

---

## Recommended Fields

| Field                 | Purpose                                    |
| --------------------- | ------------------------------------------ |
| `category`            | CRM, email, memory, evidence, system, etc. |
| `tenant_scope`        | Whether tool is tenant-scoped              |
| `idempotency`         | Whether repeated calls are safe            |
| `side_effects`        | Description of state changes               |
| `external_visibility` | Whether action is visible outside system   |
| `data_classification` | Data handled by tool                       |
| `result_filtering`    | Required filtering or redaction            |
| `timeout_ms`          | Execution timeout                          |
| `retry_policy`        | Retry behavior                             |
| `rate_limits`         | Tool usage limits                          |
| `audit_required`      | Whether audit details are required         |
| `evidence_fields`     | Fields to include in evidence              |
| `adapter_ref`         | Adapter implementation reference           |

---

## Example Tool Manifest

```json id="xq1ag4"
{
  "tool_id": "email.send",
  "name": "Send Email",
  "description": "Sends an email to an external recipient.",
  "version": "0.1.0",
  "category": "email",
  "risk_class": "high_write",
  "input_schema": {
    "type": "object",
    "required": ["to", "subject", "body"],
    "properties": {
      "to": { "type": "string" },
      "subject": { "type": "string" },
      "body": { "type": "string" }
    }
  },
  "output_schema": {
    "type": "object",
    "required": ["message_id", "status"],
    "properties": {
      "message_id": { "type": "string" },
      "status": { "type": "string" }
    }
  },
  "permissions_required": ["email:send"],
  "policy_requirements": ["external_communication_policy"],
  "approval_required": "always_for_mvp",
  "owner": "aegis",
  "status": "active",
  "side_effects": "Sends externally visible email.",
  "external_visibility": true,
  "result_filtering": {
    "redact_sensitive_fields": true
  },
  "audit_required": true,
  "evidence_fields": [
    "tool_id",
    "risk_class",
    "recipient_domain",
    "policy_decision_id",
    "approval_request_id",
    "execution_status"
  ]
}
```

---

## Tool Status Values

| Status         | Meaning                                       |
| -------------- | --------------------------------------------- |
| `draft`        | Tool manifest is being designed               |
| `active`       | Tool may be used if policy permits            |
| `deprecated`   | Tool is still available but discouraged       |
| `retired`      | Tool should not be used                       |
| `blocked`      | Tool is disabled by governance                |
| `experimental` | Tool is available only in controlled contexts |

---

## Approval Requirement Values

Possible values:

| Value               | Meaning                      |
| ------------------- | ---------------------------- |
| `never`             | Approval not required        |
| `policy_based`      | Policy decides               |
| `always`            | Approval always required     |
| `always_for_mvp`    | Approval required during MVP |
| `risk_based`        | Approval based on risk class |
| `tenant_configured` | Tenant config decides        |

---

## Side Effects

The manifest should declare side effects.

Examples:

* reads data,
* creates draft,
* updates CRM record,
* sends external email,
* deletes record,
* exports evidence,
* mutates memory,
* triggers workflow.

Side effects help policy and reviewers understand risk.

---

## Schema Validation

The Tool Broker should validate tool proposal input against `input_schema`.

Invalid input should result in:

* no execution,
* validation failure event,
* evidence note,
* failure or denial reason.

---

## Versioning

Tool manifests should be versioned.

Rules:

1. breaking schema changes require version bump,
2. risk class changes require review,
3. approval requirement changes require review,
4. permission changes require review,
5. retired tools should not execute.

---

## MVP-A Manifest Scope

MVP-A should define manifests for:

* `crm.read_contact`,
* `crm.suggest_update`,
* `email.create_draft`,
* `email.send`,
* `memory.propose_candidate`,
* `evidence.generate_pack`.

---

## Fitness Checks

Tool Manifest Schema is healthy when:

1. every executable tool has a manifest,
2. every manifest has risk class,
3. every manifest has input and output schema,
4. every manifest declares side effects,
5. high-risk manifests require approval or denial,
6. manifest version is recorded,
7. evidence fields are declared.

---

## North Star

Tool Manifests let Aegis understand what tools are before deciding whether they may be used.
