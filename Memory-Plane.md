Governed memory, retrieval, candidates, admission, correction, and supersession for **AIC Aegis**.

---

## Purpose

The **Memory Plane** governs what AI systems remember, retrieve, admit, correct, supersede, and forget.

Aegis treats memory as governed state.

Memory is not a vector dump.

Memory must be scoped, sourced, classified, admitted, correctable, auditable, and safe to use.

---

## Core Rule

Aegis Law:

> **No durable memory without admission.**

The model may propose memory.

Only the **Memory Admission Gate** can admit durable memory.

---

## Why Memory Governance Matters

Unmanaged AI memory can create serious risk.

Memory may be:

* wrong,
* stale,
* sensitive,
* misattributed,
* low-confidence,
* tenant-leaking,
* overgeneralized,
* impossible to correct,
* or used outside its proper scope.

Aegis governs memory so AI systems can remember safely and reliably.

---

## Memory Plane Responsibilities

The Memory Plane owns:

* memory records,
* memory candidates,
* memory retrieval,
* memory admission,
* memory rejection,
* memory correction,
* memory supersession,
* memory expiration,
* memory provenance,
* memory confidence,
* memory sensitivity,
* memory events,
* memory evidence references.

---

## What the Memory Plane Does Not Own

The Memory Plane does not own:

* model reasoning,
* direct prompt construction,
* tool execution,
* policy engine internals,
* evidence rendering internals,
* business outcome scoring.

It provides governed memory capabilities to the runtime and other planes.

---

## Memory Types

Initial memory types may include:

| Memory Type       | Description                                          |
| ----------------- | ---------------------------------------------------- |
| Working Memory    | Short-lived memory for a single run                  |
| Episodic Memory   | Memory of prior events or interactions               |
| Semantic Memory   | Stable facts, concepts, entities, and relationships  |
| Procedural Memory | Process or workflow knowledge                        |
| Evaluative Memory | Lessons from evals, feedback, failures, and outcomes |

---

## Memory Record

A **Memory Record** is admitted durable memory.

A memory record should include:

| Field              | Purpose                                             |
| ------------------ | --------------------------------------------------- |
| `memory_id`        | Unique memory identifier                            |
| `tenant_id`        | Tenant scope                                        |
| `subject`          | What the memory is about                            |
| `content`          | Memory content                                      |
| `memory_type`      | Working, episodic, semantic, procedural, evaluative |
| `source`           | Where the memory came from                          |
| `confidence`       | Confidence level                                    |
| `sensitivity`      | Data classification                                 |
| `status`           | Active, superseded, expired, rejected, etc.         |
| `provenance`       | Origin and lineage                                  |
| `evidence_pack_id` | Evidence reference when available                   |
| `created_at`       | Creation timestamp                                  |
| `updated_at`       | Update timestamp                                    |
| `expires_at`       | Optional expiration timestamp                       |

---

## Memory Candidate

A **Memory Candidate** is proposed memory that has not yet been admitted.

Candidates may come from:

* model output,
* user feedback,
* eval results,
* workflow outcomes,
* human entry,
* imported context,
* correction requests.

The model may propose candidates, but candidates are not trusted durable memory until admitted.

---

## Memory Admission Gate

The **Memory Admission Gate** decides whether a memory candidate becomes durable memory.

Possible decisions:

| Decision                | Meaning                                |
| ----------------------- | -------------------------------------- |
| `admit`                 | Candidate becomes durable memory       |
| `reject`                | Candidate is rejected                  |
| `queue_for_review`      | Human review required                  |
| `mark_low_confidence`   | Candidate may be stored with low trust |
| `require_more_evidence` | More proof is needed                   |
| `supersede_existing`    | Candidate replaces older memory        |
| `expire_existing`       | Related memory should expire           |

---

## Governed Retrieval

Memory retrieval should obey:

* tenant scope,
* policy,
* sensitivity,
* confidence,
* relevance,
* source,
* lifecycle status,
* expiration,
* user permissions,
* workflow permissions.

Aegis should not retrieve memory just because vector similarity is high.

---

## Vector Search Policy

Aegis may use pgvector for semantic retrieval.

But vectors are not the truth layer.

Canonical rule:

> Postgres stores truth. Vectors help find truth.

Vector search helps find candidate context.

Governance decides whether that context can be used.

---

## Memory Correction

Memory must be correctable.

Correction may occur when:

* a user disputes memory,
* feedback identifies an error,
* newer evidence contradicts older memory,
* evals reveal a memory failure,
* tenant policy changes,
* source quality changes.

Correction should preserve provenance and history where appropriate.

---

## Memory Supersession

Supersession replaces outdated memory with newer or more accurate memory.

Superseded memory should not silently disappear.

It should retain:

* previous content,
* replacement memory ID,
* reason,
* actor,
* timestamp,
* evidence reference if available.

---

## Memory Expiration

Some memory should expire.

Expiration may depend on:

* sensitivity,
* confidence,
* policy,
* tenant settings,
* source reliability,
* business relevance,
* legal or compliance requirements.

Expired memory should not be used in normal retrieval unless explicitly allowed.

---

## Memory Events

Examples:

* `memory.candidate_proposed`,
* `memory.admission_requested`,
* `memory.admitted`,
* `memory.rejected`,
* `memory.queued_for_review`,
* `memory.corrected`,
* `memory.superseded`,
* `memory.expired`,
* `memory.retrieved`,
* `memory.retrieval_denied`.

---

## MVP-A Memory Scope

MVP-A may include only minimal memory support.

Recommended MVP-A scope:

* memory candidate schema,
* no direct durable memory write from model,
* synthetic memory references in evidence if needed.

---

## MVP-B Memory Scope

MVP-B should include:

1. memory candidate proposal,
2. Memory Admission Gate,
3. basic memory record schema,
4. governed retrieval,
5. correction or supersession foundation,
6. memory events,
7. evidence references.

---

## Memory Fitness Checks

The Memory Plane is healthy when:

1. durable memory requires admission,
2. memory is tenant-scoped,
3. memory has source and provenance,
4. memory has confidence,
5. memory has sensitivity,
6. memory can be corrected,
7. memory can be superseded,
8. expired memory is not used by default,
9. retrieval obeys policy,
10. memory use can be explained in evidence.

---

## North Star

The Memory Plane exists so AI systems can remember reliably without creating unmanaged risk.
