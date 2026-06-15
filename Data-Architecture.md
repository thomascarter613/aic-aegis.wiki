PostgreSQL, pgvector, data ownership, and persistence strategy for **AIC Aegis**.

---

## Purpose

This page defines the data architecture direction for Aegis.

Aegis must persist enough information to govern, audit, evaluate, correct, and measure AI work.

---

## Core Data Rule

> **Postgres stores truth. Vectors help find truth.**

PostgreSQL is the canonical truth layer for MVP and v1.

pgvector may support semantic retrieval, but vector similarity does not determine truth, permission, or trust.

---

## Why PostgreSQL First

PostgreSQL is the right first canonical store because it supports:

* structured records,
* relational integrity,
* transactions,
* JSON where useful,
* indexing,
* migrations,
* tenant scoping,
* audit tables,
* pgvector support,
* local-first development,
* future cloud deployment.

---

## Why pgvector

pgvector can help Aegis support semantic search over governed memory and context.

But embeddings should not replace:

* provenance,
* policy,
* source,
* confidence,
* sensitivity,
* lifecycle status,
* tenant scope,
* evidence references.

---

## Core Data Groups

Aegis should eventually store:

* tenants,
* users,
* roles,
* permissions,
* agents,
* agent versions,
* workflows,
* workflow versions,
* runs,
* run events,
* model calls,
* memories,
* memory candidates,
* memory events,
* tool definitions,
* tool manifests,
* tool calls,
* policy decisions,
* approval requests,
* approval decisions,
* evidence packs,
* eval cases,
* eval packs,
* eval runs,
* eval results,
* feedback records,
* business outcomes,
* outbox events later.

---

## MVP-A Tables

MVP-A likely needs:

| Table               | Purpose                          |
| ------------------- | -------------------------------- |
| `tenants`           | Tenant identity                  |
| `agents`            | Agent identity                   |
| `workflows`         | Workflow identity                |
| `runs`              | Governed run record              |
| `run_events`        | Run timeline                     |
| `model_calls`       | Model/mock model call records    |
| `tool_definitions`  | Tool registry                    |
| `tool_calls`        | Tool proposal/execution records  |
| `policy_decisions`  | Runtime policy records           |
| `approval_requests` | Approval-gated action records    |
| `evidence_packs`    | Evidence output                  |
| `eval_results`      | Basic eval result if included    |
| `business_outcomes` | Basic outcome record if included |

---

## MVP-B Tables

MVP-B likely adds:

| Table               | Purpose                        |
| ------------------- | ------------------------------ |
| `memories`          | Admitted governed memory       |
| `memory_candidates` | Proposed memory                |
| `memory_events`     | Memory lifecycle events        |
| `feedback_records`  | Human/system feedback          |
| `eval_cases`        | Defined eval cases             |
| `eval_runs`         | Eval execution records         |
| `eval_results`      | Detailed eval results          |
| `outcome_events`    | Outcome lifecycle if separated |

---

## Tenant Scope

Tenant-owned records must include `tenant_id`.

Examples:

* runs,
* run events,
* memories,
* memory candidates,
* tool calls,
* policy decisions,
* approvals,
* evidence packs,
* eval results,
* feedback records,
* outcomes.

Aegis Law:

> No cross-tenant leakage.

---

## Data Ownership

Each bounded context owns its data semantics.

| Context         | Data Owned                                 |
| --------------- | ------------------------------------------ |
| Runtime         | runs, run events                           |
| Memory          | memories, memory candidates, memory events |
| Tool Governance | tool definitions, tool calls               |
| Policy          | policy decisions                           |
| Evidence        | evidence packs                             |
| Evaluation      | eval cases, eval runs, eval results        |
| Feedback        | feedback records                           |
| Outcome         | business outcomes                          |
| Identity        | tenants, users, roles, agents              |

---

## Data Classification

Data should be classifiable by sensitivity.

Possible classifications:

* public,
* internal,
* confidential,
* sensitive,
* restricted.

Classification should affect:

* retrieval,
* prompt assembly,
* tool authorization,
* output release,
* evidence export,
* redaction,
* retention.

---

## Evidence Storage

MVP Evidence Packs can be stored as structured JSON/Markdown in PostgreSQL.

Future versions may move large evidence exports to object storage.

Evidence should retain references to:

* run,
* events,
* model calls,
* tool calls,
* policy decisions,
* approvals,
* evals,
* feedback,
* outcomes.

---

## Migration Strategy

Database changes should be introduced through migrations.

Rules:

1. migrations are versioned,
2. migrations are reviewed,
3. destructive migrations require explicit approval,
4. schema changes update docs,
5. schema changes update tests,
6. seed data should be synthetic in MVP.

---

## Retention Strategy

MVP retention may be simple.

Future retention should consider:

* evidence retention,
* run event retention,
* memory expiration,
* audit requirements,
* privacy requirements,
* tenant deletion,
* legal hold later.

---

## Data Architecture Fitness Checks

1. Tenant-owned rows include `tenant_id`.
2. Run-related rows include `run_id` where applicable.
3. Evidence links to supporting records.
4. Memory has provenance.
5. Policy decisions are stored.
6. Tool proposals are stored.
7. Outcomes distinguish estimated vs verified.
8. Vectors do not become the truth layer.

---

## North Star

Aegis data architecture exists to make AI work provable, governable, correctable, and measurable.
