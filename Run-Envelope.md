Canonical structure of an Aegis-governed run.

---

## Purpose

The **Run Envelope** is the structured container for a governed AI run.

It connects identity, request context, workflow execution, model calls, memory, tools, policy, evidence, evals, feedback, and outcomes.

A run without an envelope is not a governed run.

---

## Definition

A Run Envelope is the authoritative execution wrapper for one AI workflow run.

It answers:

* who owns the run,
* which agent or workflow performed the work,
* what was requested,
* what happened,
* what controls were applied,
* what evidence exists,
* and what outcome resulted.

---

## Required Identity Fields

Every Run Envelope must include:

| Field       | Purpose                         |
| ----------- | ------------------------------- |
| `tenant_id` | Tenant or organization scope    |
| `agent_id`  | Agent responsible for the run   |
| `run_id`    | Unique run identifier           |
| `trace_id`  | Trace identifier across systems |

---

## Recommended Run Envelope Shape

```json
{
  "run_id": "run_123",
  "tenant_id": "tenant_abc",
  "agent_id": "agent_sales_ops",
  "workflow_id": "workflow_sales_ops_followup",
  "trace_id": "trace_xyz",
  "status": "running",
  "request": {
    "requested_by": "user_123",
    "request_type": "sales_ops_followup",
    "input_ref": "input_123",
    "created_at": "2026-06-15T12:00:00Z"
  },
  "context": {
    "memory_refs": [],
    "data_classification": "internal"
  },
  "model": {
    "model_call_refs": []
  },
  "tools": {
    "tool_proposal_refs": [],
    "tool_call_refs": []
  },
  "policy": {
    "policy_decision_refs": []
  },
  "approvals": {
    "approval_request_refs": []
  },
  "evidence": {
    "evidence_pack_id": null,
    "evidence_level": null
  },
  "evals": {
    "eval_result_refs": []
  },
  "feedback": {
    "feedback_record_refs": []
  },
  "outcomes": {
    "business_outcome_refs": []
  },
  "timestamps": {
    "created_at": "2026-06-15T12:00:00Z",
    "started_at": null,
    "completed_at": null,
    "failed_at": null
  }
}
```

---

## Run Envelope Responsibilities

The Run Envelope should:

* identify the run,
* scope the run to a tenant,
* connect all run artifacts,
* support evidence generation,
* support timeline reconstruction,
* support audit review,
* support eval attachment,
* support feedback and outcome linkage.

---

## What Belongs in the Run Envelope

The Run Envelope should reference:

* request input,
* workflow,
* agent,
* model calls,
* memory records,
* tool proposals,
* tool calls,
* policy decisions,
* approvals,
* evidence packs,
* eval results,
* feedback records,
* business outcomes.

---

## What Should Not Belong in the Run Envelope

The Run Envelope should not become a dumping ground for everything.

Avoid storing:

* full large documents,
* raw external system payloads,
* secrets,
* credentials,
* excessive tool outputs,
* unredacted sensitive data,
* provider-specific SDK objects.

Use references where possible.

---

## Run Envelope States

The envelope status should reflect the run lifecycle.

Common states:

* `created`,
* `running`,
* `waiting_for_approval`,
* `blocked`,
* `completed`,
* `failed`,
* `cancelled`.

---

## MVP Requirements

MVP-A should support a minimal Run Envelope with:

1. `tenant_id`,
2. `agent_id`,
3. `run_id`,
4. `trace_id`,
5. `workflow_id`,
6. status,
7. request reference,
8. model call references,
9. tool proposal references,
10. policy decision references,
11. evidence pack reference,
12. timestamps.

---

## Fitness Checks

The Run Envelope is valid when:

1. required identity exists,
2. status is valid,
3. tenant scope is present,
4. run events can be linked,
5. policy decisions can be linked,
6. tool proposals can be linked,
7. evidence can be generated from envelope references,
8. no secrets are stored in the envelope.

---

## North Star

The Run Envelope exists so every AI run can be identified, governed, reconstructed, and proven.
