`tenant_id`, `agent_id`, `run_id`, and `trace_id` model.

---

## Purpose

Trace Identity makes Aegis-governed work attributable, auditable, and isolated.

Every governed run must be traceable across runtime, model calls, tool proposals, policy decisions, evidence, evals, feedback, and outcomes.

Aegis Law:

> **No AI action without identity.**

---

## Required Identity Fields

Every governed run must include:

| Field       | Purpose                                                 |
| ----------- | ------------------------------------------------------- |
| `tenant_id` | Defines organizational ownership and isolation boundary |
| `agent_id`  | Identifies the agent or workflow actor                  |
| `run_id`    | Identifies the governed run                             |
| `trace_id`  | Connects related events, logs, calls, and records       |

---

## Tenant ID

`tenant_id` identifies the tenant or organization that owns the run.

It protects against cross-tenant leakage.

Tenant-owned records should include `tenant_id`, including:

* runs,
* run events,
* memory,
* tool calls,
* policy decisions,
* approvals,
* evidence packs,
* eval results,
* feedback records,
* outcomes.

---

## Agent ID

`agent_id` identifies the agent, workflow, or automated actor responsible for the run.

It helps answer:

* which agent acted,
* which workflow version was used,
* which permissions applied,
* what evidence should be linked,
* which evals are relevant.

---

## Run ID

`run_id` identifies one governed execution.

It links:

* run envelope,
* run events,
* model calls,
* tool proposals,
* policy decisions,
* approvals,
* evidence,
* evals,
* feedback,
* outcomes.

---

## Trace ID

`trace_id` connects activity across system boundaries.

It should travel through:

* API request,
* runtime handler,
* model call,
* tool broker,
* policy adapter,
* worker jobs,
* evidence generator,
* eval runner,
* telemetry,
* logs.

---

## Additional Useful Identity Fields

Future records may also include:

* `user_id`,
* `workflow_id`,
* `workflow_version_id`,
* `agent_version_id`,
* `model_call_id`,
* `tool_call_id`,
* `policy_decision_id`,
* `evidence_pack_id`,
* `eval_result_id`,
* `business_outcome_id`.

---

## Identity Example

```json
{
  "tenant_id": "tenant_aic",
  "agent_id": "agent_sales_ops",
  "run_id": "run_20260615_001",
  "trace_id": "trace_abc123",
  "workflow_id": "workflow_sales_ops_followup",
  "workflow_version": "0.1.0"
}
```

---

## Identity Rules

1. No governed run without identity.
2. Tenant-owned records must be tenant-scoped.
3. Tool calls must link to run and trace.
4. Policy decisions must link to run and trace.
5. Evidence must link to run and trace.
6. Outcomes must link to run and evidence.
7. Identity must be consistent across events.

---

## Trace Identity and Evidence

Evidence Packs should include trace identity.

This lets reviewers connect:

* request,
* model call,
* tool decision,
* approval,
* output,
* eval,
* outcome.

---

## Trace Identity and Tenant Isolation

Tenant identity is a safety boundary.

Aegis must prevent:

* cross-tenant memory retrieval,
* cross-tenant evidence access,
* cross-tenant outcome visibility,
* cross-tenant tool authorization,
* cross-tenant policy confusion.

---

## MVP-A Requirements

MVP-A must include:

1. `tenant_id`,
2. `agent_id`,
3. `run_id`,
4. `trace_id`,
5. propagation across run events,
6. inclusion in Evidence Pack.

---

## North Star

Trace Identity exists so Aegis can always answer: who, what, when, where, why, and under whose authority.
