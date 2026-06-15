pgvector helps find truth; it is not the truth layer.

---

## Purpose

Vector search can help Aegis retrieve relevant memory and context.

But vector search must not become the source of truth.

This page defines how Aegis should use pgvector and embeddings safely.

---

## Core Rule

> **Postgres stores truth. Vectors help find truth.**

Vector similarity is useful for retrieval.

It does not determine:

* truth,
* permission,
* confidence,
* policy,
* tenant scope,
* sensitivity,
* admission,
* correctness.

---

## Why Vector Search Is Useful

Vector search helps find semantically related information.

It can support:

* memory retrieval,
* context discovery,
* similar run lookup,
* related evidence lookup,
* feedback clustering,
* eval failure clustering,
* duplicate detection.

---

## Why Vector Search Is Risky

Vector search can return content that is:

* semantically similar but wrong,
* stale,
* sensitive,
* out of tenant scope,
* low-confidence,
* superseded,
* expired,
* irrelevant to the current workflow,
* not allowed by policy.

Relevance is not permission.

---

## Vector Search Governance Rule

Vector search results must be filtered through governance.

Recommended flow:

```text
query
  -> vector search returns candidates
  -> filter by tenant_id
  -> filter by lifecycle status
  -> filter by sensitivity
  -> filter by confidence
  -> filter by source/provenance
  -> check policy
  -> return allowed memory refs
  -> record retrieval event
```

---

## What Vectors May Store

Embeddings may be stored for:

* admitted memory records,
* memory candidates,
* evidence summaries,
* eval summaries,
* feedback records,
* run summaries,
* documentation chunks later.

The embedding itself is not the trusted record.

---

## What Vectors Must Not Decide Alone

Vector search must not decide:

* whether memory is true,
* whether memory is allowed,
* whether memory should be admitted,
* whether memory can cross tenant boundaries,
* whether memory is safe for prompt inclusion,
* whether sensitive data can be exported,
* whether a business outcome is valid.

---

## pgvector Role

pgvector is useful because it can live near the canonical PostgreSQL data model.

It supports local-first development and avoids requiring a separate vector database for MVP.

Aegis may later support other vector stores through adapters.

---

## Vector Metadata

Vector records should preserve metadata or references for:

| Field         | Purpose                                |
| ------------- | -------------------------------------- |
| `tenant_id`   | Tenant filtering                       |
| `record_type` | Memory, evidence, feedback, eval, etc. |
| `record_id`   | Canonical record reference             |
| `status`      | Active, expired, superseded, etc.      |
| `sensitivity` | Data classification                    |
| `confidence`  | Trust level                            |
| `source_type` | Source type                            |
| `created_at`  | Creation timestamp                     |
| `updated_at`  | Update timestamp                       |

---

## Retrieval Safety

Before using vector results, Aegis should check:

1. Is the result tenant-scoped?
2. Is it active?
3. Is it allowed by policy?
4. Is sensitivity acceptable?
5. Is confidence sufficient?
6. Is provenance available?
7. Is it relevant to this workflow?
8. Is it safe to include in model context?

---

## MVP-B Scope

MVP-B may use pgvector if useful, but does not require advanced vector infrastructure.

Minimum acceptable MVP-B approach:

* store memory records in Postgres,
* optionally store embeddings,
* retrieve by simple search first,
* add vector search behind an adapter when needed,
* always filter results through governance.

---

## Future Adapter Strategy

Aegis may later support:

* pgvector,
* Qdrant,
* Weaviate,
* Pinecone,
* Elasticsearch vector search,
* local embedding stores.

These should be adapters.

They should not define the Memory domain.

---

## Vector Search Events

Examples:

* `memory.vector_search_requested`,
* `memory.vector_candidates_found`,
* `memory.vector_candidate_filtered`,
* `memory.retrieved`,
* `memory.retrieval_denied`.

---

## Fitness Checks

Vector search policy is healthy when:

1. vectors never replace canonical records,
2. vector results are tenant-filtered,
3. vector results are policy-filtered,
4. expired memory is excluded,
5. superseded memory is excluded,
6. sensitive memory is protected,
7. low-confidence memory is handled carefully,
8. retrieval is recorded in events,
9. evidence can show what memory was used.

---

## North Star

Vector search should help Aegis find useful context without weakening governance, truth, or tenant safety.
