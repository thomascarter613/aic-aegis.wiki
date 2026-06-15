Required fields for admitted durable memory.

---

## Purpose

A **Memory Record** is admitted durable memory.

It has passed through the Memory Admission Gate and may be used in future governed AI runs, subject to retrieval rules and policy.

This page defines the recommended schema for Memory Records.

---

## Core Rule

Aegis Law:

> **No durable memory without admission.**

A Memory Record must not be created directly from model output without admission.

---

## Memory Record Definition

A Memory Record is a durable, governed, tenant-scoped unit of memory.

It should explain:

* what is remembered,
* who owns it,
* where it came from,
* how reliable it is,
* how sensitive it is,
* whether it is active,
* how it can be corrected,
* when it should expire,
* what evidence supports it.

---

## Required Fields

| Field                   |          Type | Required | Purpose                                             |
| ----------------------- | ------------: | -------: | --------------------------------------------------- |
| `memory_id`             |        string |      Yes | Unique memory identifier                            |
| `tenant_id`             |        string |      Yes | Tenant scope                                        |
| `memory_type`           |        string |      Yes | Working, episodic, semantic, procedural, evaluative |
| `subject`               |        string |      Yes | What the memory is about                            |
| `content`               | string/object |      Yes | Memory content                                      |
| `source_type`           |        string |      Yes | Model, human, tool, feedback, eval, import, system  |
| `source_ref`            |        string |      Yes | Source record reference                             |
| `confidence`            | string/number |      Yes | Trust level                                         |
| `sensitivity`           |        string |      Yes | Data classification                                 |
| `status`                |        string |      Yes | Active, superseded, expired, archived               |
| `created_at`            |     timestamp |      Yes | Creation time                                       |
| `updated_at`            |     timestamp |      Yes | Last update time                                    |
| `created_by`            |        string |      Yes | Actor or system that created memory                 |
| `admission_decision_id` |        string |      Yes | Admission decision reference                        |

---

## Recommended Fields

| Field                     | Purpose                                         |
| ------------------------- | ----------------------------------------------- |
| `summary`                 | Human-readable summary                          |
| `tags`                    | Search/filter labels                            |
| `entity_refs`             | Related users, accounts, workflows, tools, etc. |
| `evidence_pack_id`        | Supporting Evidence Pack                        |
| `run_id`                  | Run that produced or supported memory           |
| `trace_id`                | Trace reference                                 |
| `expires_at`              | Expiration timestamp                            |
| `supersedes_memory_id`    | Memory this replaces                            |
| `superseded_by_memory_id` | Replacement memory                              |
| `correction_of_memory_id` | Memory this corrects                            |
| `policy_refs`             | Related policy decisions                        |
| `embedding_ref`           | Reference to embedding/vector, not truth itself |
| `version`                 | Memory record version                           |

---

## Example Memory Record

```json
{
  "memory_id": "mem_123",
  "tenant_id": "tenant_aic",
  "memory_type": "semantic",
  "subject": "customer:acme_hvac",
  "content": {
    "fact": "Acme HVAC prefers approval before customer emails are sent.",
    "scope": "sales_ops_followup"
  },
  "source_type": "conversation",
  "source_ref": "run_20260615_001",
  "confidence": "medium",
  "sensitivity": "internal",
  "status": "active",
  "created_by": "memory_admission_gate",
  "admission_decision_id": "mad_123",
  "evidence_pack_id": "evp_123",
  "run_id": "run_20260615_001",
  "trace_id": "trace_abc123",
  "created_at": "2026-06-15T12:00:00Z",
  "updated_at": "2026-06-15T12:00:00Z",
  "expires_at": null,
  "version": "1.0"
}
```

---

## Status Values

Initial status values:

| Status              | Meaning                                    |
| ------------------- | ------------------------------------------ |
| `active`            | Can be retrieved if policy permits         |
| `low_confidence`    | Can be retrieved only under stricter rules |
| `queued_for_review` | Not fully admitted yet                     |
| `superseded`        | Replaced by newer memory                   |
| `corrected`         | Corrected by later record                  |
| `expired`           | No longer active                           |
| `archived`          | Preserved but not normally retrieved       |
| `deleted`           | Removed according to policy                |

---

## Confidence Values

Initial confidence values:

| Confidence | Meaning                                |
| ---------- | -------------------------------------- |
| `low`      | Weak evidence or uncertain source      |
| `medium`   | Reasonable evidence or human-supported |
| `high`     | Strong evidence or verified source     |
| `unknown`  | Confidence not established             |

---

## Sensitivity Values

Initial sensitivity values:

| Sensitivity    | Meaning                        |
| -------------- | ------------------------------ |
| `public`       | Safe for broad use             |
| `internal`     | Internal business use          |
| `confidential` | Sensitive business information |
| `sensitive`    | Requires special handling      |
| `restricted`   | Highest protection level       |

---

## Schema Rules

1. Every Memory Record must have `tenant_id`.
2. Every Memory Record must have provenance.
3. Every Memory Record must have confidence.
4. Every Memory Record must have sensitivity.
5. Every durable memory must link to an admission decision.
6. Superseded memory should not be silently deleted.
7. Expired memory should not be retrieved by default.
8. Embeddings are references, not truth.

---

## MVP-B Scope

MVP-B should implement a basic Memory Record schema with:

* `memory_id`,
* `tenant_id`,
* `memory_type`,
* `subject`,
* `content`,
* `source_type`,
* `source_ref`,
* `confidence`,
* `sensitivity`,
* `status`,
* `created_at`,
* `updated_at`,
* `admission_decision_id`.

---

## North Star

The Memory Record Schema exists so durable memory can be trusted, reviewed, corrected, expired, and governed.
