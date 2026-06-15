Memory as governed state, not a vector dump.

---

## Purpose

The **Memory Architecture** defines how AIC Aegis stores, retrieves, admits, corrects, supersedes, expires, and audits memory.

Aegis treats memory as governed state.

Memory is not just text stored in a vector database.

Memory is part of the AI reliability control plane.

---

## Core Rule

Aegis Law:

> **No durable memory without admission.**

The model may propose memory.

The platform decides whether that memory becomes durable.

---

## Core Memory Principle

> **Memory is governed state, not a vector dump.**

Aegis memory must be:

* tenant-scoped,
* sourced,
* classified,
* confidence-scored,
* admitted,
* correctable,
* supersedable,
* expirable,
* auditable,
* evidence-linked where possible.

---

## Why Memory Governance Matters

AI memory can improve usefulness, continuity, and personalization.

But unmanaged memory can become dangerous.

Unmanaged memory may be:

* wrong,
* stale,
* sensitive,
* overgeneralized,
* misattributed,
* hallucinated,
* low-confidence,
* tenant-leaking,
* impossible to correct,
* impossible to explain.

Aegis exists to make memory usable without making it uncontrolled.

---

## What the Memory Architecture Owns

The Memory Architecture owns:

* memory types,
* memory records,
* memory candidates,
* memory admission,
* memory retrieval,
* memory correction,
* memory supersession,
* memory expiration,
* memory provenance,
* memory confidence,
* memory sensitivity,
* memory lifecycle status,
* memory events,
* memory evidence references.

---

## What the Memory Architecture Does Not Own

The Memory Architecture does not own:

* model reasoning,
* prompt generation by itself,
* tool execution,
* policy engine internals,
* evidence rendering internals,
* business outcome calculation.

Memory supports governed AI work.

It does not replace runtime, policy, evidence, or evals.

---

## Core Memory Flow

```text
run context
  -> memory retrieval request
  -> tenant and policy checks
  -> retrieve candidate memories
  -> filter by sensitivity, confidence, lifecycle, and relevance
  -> return allowed memory refs
  -> model uses allowed context
  -> model proposes memory candidate if applicable
  -> Memory Admission Gate reviews candidate
  -> admit, reject, queue, supersede, or expire
  -> record memory event
  -> link to evidence
```

---

## Memory System Components

| Component               | Purpose                                                       |
| ----------------------- | ------------------------------------------------------------- |
| Memory Record           | Admitted durable memory                                       |
| Memory Candidate        | Proposed memory not yet admitted                              |
| Memory Admission Gate   | Decides whether memory becomes durable                        |
| Memory Retrieval Policy | Determines what memory can be used                            |
| Memory Provenance       | Explains where memory came from                               |
| Memory Lifecycle        | Tracks active, rejected, superseded, expired, archived states |
| Memory Events           | Records memory activity                                       |
| Memory Search           | Finds potentially relevant memory                             |
| Memory Evidence Link    | Connects memory to evidence and source records                |

---

## Memory Lifecycle

A memory item may move through these states:

```text
candidate
  -> queued_for_review
  -> admitted
  -> active
  -> corrected
  -> superseded
  -> expired
  -> archived
```

Rejected path:

```text
candidate
  -> rejected
```

---

## Memory and Policy

Memory operations may require policy checks.

Policy may apply to:

* retrieval,
* prompt inclusion,
* memory candidate creation,
* memory admission,
* memory correction,
* memory export,
* memory deletion,
* cross-workflow reuse.

Sensitive memory should not be retrieved just because it is semantically relevant.

---

## Memory and Evidence

Memory should be explainable.

Evidence Packs should reference:

* what memory was retrieved,
* why it was allowed,
* what memory was used,
* what memory was proposed,
* what memory was admitted or rejected,
* what evidence supports the memory.

---

## MVP-A Memory Scope

MVP-A may keep memory minimal.

Recommended MVP-A memory scope:

1. define memory candidate schema,
2. prevent direct durable memory writes by model,
3. include placeholder memory references in evidence where useful,
4. document Memory Admission Gate behavior.

---

## MVP-B Memory Scope

MVP-B should implement:

1. memory records,
2. memory candidates,
3. Memory Admission Gate,
4. governed memory retrieval,
5. memory events,
6. memory evidence references,
7. basic correction or supersession path.

---

## Fitness Checks

Memory architecture is healthy when:

1. the model cannot directly write durable memory,
2. every durable memory record has tenant scope,
3. every memory record has source or provenance,
4. every memory record has confidence,
5. every memory record has sensitivity classification,
6. every retrieval obeys tenant and policy scope,
7. memory can be corrected,
8. memory can be superseded,
9. memory can expire,
10. memory use appears in evidence.

---

## North Star

The Memory Architecture exists so AI systems can remember reliably without creating unmanaged risk.
