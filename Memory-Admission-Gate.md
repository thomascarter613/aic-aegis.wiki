Who or what decides memory becomes durable.

---

## Purpose

The **Memory Admission Gate** decides whether proposed memory becomes durable memory.

It protects Aegis from storing hallucinated, sensitive, stale, low-confidence, or unsafe memory as trusted state.

---

## Core Rule

Aegis Law:

> **No durable memory without admission.**

The model may propose memory.

The Memory Admission Gate decides.

---

## Admission Gate Responsibilities

The Memory Admission Gate should:

* receive Memory Candidates,
* validate candidate schema,
* check tenant scope,
* check source and provenance,
* check confidence,
* check sensitivity,
* check policy,
* check conflicts with existing memory,
* decide admission outcome,
* record admission decision,
* create Memory Record if admitted,
* update candidate status,
* emit memory events,
* link evidence.

---

## Admission Decision Values

| Decision                | Meaning                                   |
| ----------------------- | ----------------------------------------- |
| `admit`                 | Candidate becomes durable memory          |
| `reject`                | Candidate is not stored as durable memory |
| `queue_for_review`      | Human review required                     |
| `require_more_evidence` | Candidate lacks sufficient support        |
| `mark_low_confidence`   | Candidate is admitted with limited trust  |
| `supersede_existing`    | Candidate replaces existing memory        |
| `expire_existing`       | Related memory should expire              |
| `defer`                 | Decision postponed                        |

---

## Admission Decision Record

An admission decision should include:

| Field                   | Purpose                            |
| ----------------------- | ---------------------------------- |
| `admission_decision_id` | Unique decision ID                 |
| `memory_candidate_id`   | Candidate being reviewed           |
| `tenant_id`             | Tenant scope                       |
| `run_id`                | Run reference                      |
| `trace_id`              | Trace reference                    |
| `decision`              | Admission outcome                  |
| `reason`                | Human-readable explanation         |
| `decided_by`            | Human, system, policy, or reviewer |
| `policy_decision_refs`  | Related policy decisions           |
| `evidence_refs`         | Supporting evidence                |
| `created_memory_id`     | Memory Record if admitted          |
| `decided_at`            | Timestamp                          |

---

## Admission Flow

```text
Memory Candidate proposed
  -> validate candidate
  -> check tenant scope
  -> check policy
  -> check source/provenance
  -> check confidence
  -> check sensitivity
  -> check conflicts
  -> decide admit/reject/review/etc.
  -> record decision
  -> update candidate status
  -> create or update Memory Record if needed
  -> emit memory event
  -> link to evidence
```

---

## Automatic Admission

Some memory may be admitted automatically if it is low-risk and strongly sourced.

Examples:

* system-generated workflow metadata,
* explicitly confirmed human preferences,
* eval result summaries,
* non-sensitive operational facts.

Automatic admission still requires a recorded admission decision.

---

## Human Review

Human review should be required when memory is:

* sensitive,
* high-impact,
* low-confidence,
* contradicted by existing memory,
* derived only from model inference,
* related to customer commitments,
* related to policy or compliance,
* procedural or behavior-changing.

---

## Rejection Reasons

Common rejection reasons:

* insufficient evidence,
* hallucination risk,
* low confidence,
* sensitive data,
* tenant scope unclear,
* contradicted by known memory,
* not useful,
* policy denied,
* source untrusted,
* duplicate memory.

---

## Conflict Detection

The Admission Gate should check whether the candidate conflicts with existing memory.

Examples:

* old memory says customer prefers phone,
* candidate says customer prefers email,
* candidate may supersede old memory,
* human review may be required.

---

## Admission and Evidence

Evidence should show:

* what memory was proposed,
* who or what proposed it,
* why it was admitted or rejected,
* what source supported it,
* what policy applied,
* what memory record was created.

---

## MVP-B Scope

MVP-B should implement:

1. candidate review,
2. admit decision,
3. reject decision,
4. admission decision record,
5. Memory Record creation,
6. candidate status update,
7. evidence reference.

---

## Fitness Checks

The Memory Admission Gate is healthy when:

1. no durable memory bypasses admission,
2. every admission has a decision record,
3. admission decisions include reasons,
4. tenant scope is checked,
5. source and confidence are checked,
6. sensitive memory requires stronger review,
7. rejected candidates remain auditable,
8. admitted memory links back to evidence.

---

## North Star

The Memory Admission Gate exists so Aegis can learn without blindly trusting the model.
