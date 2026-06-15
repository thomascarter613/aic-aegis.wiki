Tenant scope, sensitivity, confidence, source, and policy.

---

## Purpose

Memory Retrieval Rules define when memory can be retrieved and used by an AI workflow.

Aegis should not retrieve memory merely because it is semantically similar.

Memory retrieval must obey governance.

---

## Core Principle

> Relevance is not permission.

A memory may be relevant and still not allowed.

Retrieval should consider:

* tenant scope,
* policy,
* sensitivity,
* confidence,
* lifecycle status,
* source,
* workflow scope,
* user permissions,
* evidence support.

---

## Retrieval Flow

```text
memory retrieval request
  -> identify tenant, run, agent, workflow, user
  -> check policy
  -> search candidate memory
  -> filter by tenant
  -> filter by lifecycle status
  -> filter by sensitivity
  -> filter by confidence
  -> filter by source/provenance
  -> filter by workflow permission
  -> return allowed memory refs
  -> record memory.retrieved event
```

---

## Required Retrieval Inputs

| Field            | Purpose                         |
| ---------------- | ------------------------------- |
| `tenant_id`      | Tenant scope                    |
| `run_id`         | Current governed run            |
| `trace_id`       | Trace reference                 |
| `agent_id`       | Agent requesting memory         |
| `workflow_id`    | Workflow context                |
| `user_id`        | User context when applicable    |
| `purpose`        | Why memory is being retrieved   |
| `query`          | Search or retrieval request     |
| `policy_context` | Data needed for policy decision |

---

## Tenant Scope Rule

Memory must be tenant-scoped.

Aegis Law:

> No cross-tenant leakage.

A memory record from one tenant must not be retrieved for another tenant unless an explicit, governed, policy-approved sharing model exists.

MVP should not support cross-tenant memory sharing.

---

## Sensitivity Rule

Sensitive memory requires stricter handling.

| Sensitivity    | Default Retrieval Behavior                    |
| -------------- | --------------------------------------------- |
| `public`       | May be retrieved when relevant                |
| `internal`     | May be retrieved within tenant/workflow scope |
| `confidential` | Requires stricter policy                      |
| `sensitive`    | Requires explicit policy permission           |
| `restricted`   | Denied by default unless explicitly allowed   |

---

## Confidence Rule

Low-confidence memory should not be used as trusted fact.

| Confidence | Retrieval Guidance                      |
| ---------- | --------------------------------------- |
| `high`     | Can be used if policy permits           |
| `medium`   | Can be used with attribution or caution |
| `low`      | Use only with warning or review         |
| `unknown`  | Do not use as trusted memory by default |

---

## Source Rule

Memory source matters.

Stronger sources:

* verified human input,
* approved business record,
* evidence-backed run,
* eval result,
* tool result from trusted system.

Weaker sources:

* model inference,
* unverified summary,
* imported untrusted data,
* stale document,
* unsupported claim.

Weakly sourced memory may require review.

---

## Lifecycle Rule

Only active memory should be retrieved by default.

| Status              | Default Retrieval Behavior               |
| ------------------- | ---------------------------------------- |
| `active`            | Eligible                                 |
| `low_confidence`    | Restricted                               |
| `queued_for_review` | Not eligible by default                  |
| `superseded`        | Not eligible by default                  |
| `expired`           | Not eligible                             |
| `archived`          | Not eligible unless explicitly requested |
| `deleted`           | Not eligible                             |

---

## Workflow Scope Rule

Some memory may only apply to specific workflows.

Examples:

* sales workflow memory,
* support workflow memory,
* compliance workflow memory,
* internal operations memory.

Memory should not be reused across workflows without proper scope.

---

## Retrieval Event

A memory retrieval event should record:

| Field                | Purpose                                         |
| -------------------- | ----------------------------------------------- |
| `event_type`         | `memory.retrieved` or `memory.retrieval_denied` |
| `tenant_id`          | Tenant scope                                    |
| `run_id`             | Run reference                                   |
| `trace_id`           | Trace reference                                 |
| `memory_ids`         | Returned memory IDs                             |
| `denied_memory_ids`  | Denied memory IDs when safe to record           |
| `reason`             | Why retrieval was allowed or denied             |
| `policy_decision_id` | Policy reference                                |
| `occurred_at`        | Timestamp                                       |

---

## MVP-B Scope

MVP-B should implement:

1. tenant-scoped retrieval,
2. lifecycle status filtering,
3. sensitivity filtering,
4. confidence filtering,
5. retrieval event recording,
6. evidence references to used memory.

---

## Fitness Checks

Memory retrieval is healthy when:

1. retrieval is tenant-scoped,
2. retrieval obeys policy,
3. expired memory is excluded,
4. superseded memory is excluded,
5. sensitive memory is filtered,
6. low-confidence memory is handled carefully,
7. memory use is recorded,
8. evidence shows what memory was used.

---

## North Star

Memory retrieval should help AI remember the right things without violating scope, trust, privacy, or policy.
