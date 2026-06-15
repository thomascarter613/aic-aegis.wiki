How AI proposes memory.

---

## Purpose

A **Memory Candidate** is proposed memory that has not yet become durable memory.

The model may propose memory, but it must not directly write admitted memory.

The Memory Candidate Schema defines how proposed memory enters Aegis safely.

---

## Core Rule

Aegis Law:

> **No durable memory without admission.**

A Memory Candidate is not trusted memory.

It is a proposal.

---

## Memory Candidate Definition

A Memory Candidate is a structured proposal to remember something.

It may come from:

* model output,
* user feedback,
* eval result,
* tool result,
* human suggestion,
* workflow observation,
* imported data.

The Memory Admission Gate decides what happens next.

---

## Required Fields

| Field                 |          Type | Required | Purpose                              |
| --------------------- | ------------: | -------: | ------------------------------------ |
| `memory_candidate_id` |        string |      Yes | Unique candidate identifier          |
| `tenant_id`           |        string |      Yes | Tenant scope                         |
| `run_id`              |        string |      Yes | Run where candidate was proposed     |
| `trace_id`            |        string |      Yes | Trace reference                      |
| `proposed_by`         | string/object |      Yes | Model, human, system, eval, feedback |
| `memory_type`         |        string |      Yes | Proposed memory type                 |
| `subject`             |        string |      Yes | What the candidate is about          |
| `proposed_content`    | string/object |      Yes | Proposed memory content              |
| `source_type`         |        string |      Yes | Source category                      |
| `source_ref`          |        string |      Yes | Source reference                     |
| `confidence`          | string/number |      Yes | Proposed confidence                  |
| `sensitivity`         |        string |      Yes | Data classification                  |
| `status`              |        string |      Yes | Candidate status                     |
| `created_at`          |     timestamp |      Yes | Creation time                        |

---

## Recommended Fields

| Field                      | Purpose                           |
| -------------------------- | --------------------------------- |
| `reason`                   | Why this memory is being proposed |
| `supporting_evidence_refs` | Evidence supporting candidate     |
| `contradiction_refs`       | Possible conflicting memory       |
| `related_memory_ids`       | Existing related memory           |
| `suggested_ttl`            | Proposed expiration               |
| `suggested_scope`          | Workflow/user/tenant scope        |
| `review_required`          | Whether human review is needed    |
| `policy_decision_refs`     | Policy checks related to proposal |
| `model_call_id`            | Model call that proposed memory   |
| `tool_call_id`             | Tool result that contributed      |
| `feedback_id`              | Feedback source if applicable     |
| `eval_result_id`           | Eval source if applicable         |

---

## Example Memory Candidate

```json
{
  "memory_candidate_id": "mc_123",
  "tenant_id": "tenant_aic",
  "run_id": "run_20260615_001",
  "trace_id": "trace_abc123",
  "proposed_by": {
    "type": "model",
    "id": "mock_model_provider"
  },
  "memory_type": "semantic",
  "subject": "customer:acme_hvac",
  "proposed_content": {
    "fact": "Acme HVAC does not want customer emails sent without approval."
  },
  "source_type": "conversation",
  "source_ref": "input_conversation_123",
  "confidence": "medium",
  "sensitivity": "internal",
  "status": "proposed",
  "reason": "Customer explicitly stated approval preference.",
  "supporting_evidence_refs": [
    "evp_123"
  ],
  "suggested_scope": "tenant",
  "review_required": true,
  "created_at": "2026-06-15T12:05:00Z"
}
```

---

## Candidate Status Values

| Status                    | Meaning                         |
| ------------------------- | ------------------------------- |
| `proposed`                | Candidate created               |
| `queued_for_review`       | Waiting for review              |
| `admitted`                | Accepted as durable memory      |
| `rejected`                | Not accepted                    |
| `needs_more_evidence`     | Insufficient support            |
| `superseded_by_candidate` | Replaced before admission       |
| `expired`                 | Candidate expired before review |

---

## Candidate Sources

Candidate sources may include:

| Source        | Description                       |
| ------------- | --------------------------------- |
| `model`       | Proposed by model output          |
| `human`       | Proposed by human                 |
| `feedback`    | Derived from feedback             |
| `eval`        | Derived from eval result          |
| `tool_result` | Derived from tool output          |
| `workflow`    | Derived from workflow observation |
| `import`      | Imported from external data       |
| `system`      | Created by system rule            |

---

## Candidate Admission Outcomes

The Memory Admission Gate may decide:

* admit,
* reject,
* queue for review,
* require more evidence,
* mark low confidence,
* supersede existing memory,
* expire related memory.

---

## Candidate Rules

1. A candidate is not durable memory.
2. A model may propose a candidate.
3. A model may not directly admit memory.
4. Candidates must be tenant-scoped.
5. Candidates must have source references.
6. Candidates should include confidence and sensitivity.
7. Candidates should be evidence-linked where possible.
8. Candidate decisions should be recorded.

---

## MVP-B Scope

MVP-B should implement Memory Candidates with:

* candidate creation,
* candidate listing,
* admission decision,
* rejection decision,
* evidence link,
* run link,
* status lifecycle.

---

## North Star

The Memory Candidate Schema lets Aegis learn from AI work without letting AI write trusted memory directly.

---
