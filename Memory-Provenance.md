Source, evidence references, confidence, and trust chain.

---

## Purpose

Memory Provenance explains where memory came from and why it should or should not be trusted.

Aegis memory must be reviewable.

If Aegis cannot explain where memory came from, it should not treat that memory as trusted durable state.

---

## Core Principle

> Memory without provenance is not trustworthy memory.

A memory record should answer:

1. Where did this come from?
2. Who or what created it?
3. What run produced it?
4. What evidence supports it?
5. What policy applied?
6. What confidence does it have?
7. Has it been corrected or superseded?

---

## Provenance Fields

Memory Records should include:

| Field                   | Purpose                               |
| ----------------------- | ------------------------------------- |
| `source_type`           | Type of source                        |
| `source_ref`            | Reference to source record            |
| `created_by`            | Actor or system that created memory   |
| `admission_decision_id` | Admission decision reference          |
| `evidence_pack_id`      | Supporting Evidence Pack              |
| `run_id`                | Run where memory originated           |
| `trace_id`              | Trace reference                       |
| `model_call_id`         | Model call if model proposed it       |
| `tool_call_id`          | Tool call if tool result supported it |
| `feedback_id`           | Feedback source if applicable         |
| `eval_result_id`        | Eval source if applicable             |
| `confidence`            | Trust level                           |
| `sensitivity`           | Data classification                   |

---

## Source Types

Possible source types:

| Source Type    | Description                           |
| -------------- | ------------------------------------- |
| `human`        | Explicit human input or review        |
| `model`        | Model-proposed memory                 |
| `tool_result`  | Result from a tool or business system |
| `conversation` | Conversation or interaction           |
| `feedback`     | Derived from human/system feedback    |
| `eval`         | Derived from eval result              |
| `workflow`     | Derived from workflow execution       |
| `import`       | Imported data                         |
| `system`       | System-generated memory               |

---

## Trust Chain

A trust chain connects memory to its supporting records.

Example:

```text
Memory Record
  -> Admission Decision
  -> Memory Candidate
  -> Run
  -> Model Call / Tool Result / Feedback
  -> Evidence Pack
  -> Policy Decision
```

The trust chain lets a reviewer understand why a memory exists.

---

## Provenance and Confidence

Provenance should influence confidence.

Examples:

| Provenance                      | Likely Confidence |
| ------------------------------- | ----------------- |
| Verified human input            | High              |
| Trusted tool result             | High              |
| Evidence-backed workflow result | Medium to high    |
| Model inference only            | Low to medium     |
| Imported unverified data        | Low to medium     |
| Contradicted source             | Low               |

---

## Provenance and Policy

Policy may restrict memory based on provenance.

Examples:

* model-only memory may require review,
* sensitive memory may require evidence,
* low-confidence memory may not be retrieved,
* imported memory may require validation,
* restricted data may be denied admission.

---

## Evidence References

Evidence references are essential for important memory.

Evidence should show:

* original source,
* model output if applicable,
* admission decision,
* policy decision,
* reviewer decision,
* supporting tool results,
* related feedback or evals.

---

## Provenance Events

Examples:

* `memory.provenance_attached`,
* `memory.provenance_missing`,
* `memory.provenance_updated`,
* `memory.evidence_linked`,
* `memory.confidence_changed`.

---

## Missing Provenance

If provenance is missing, Aegis should:

* lower confidence,
* restrict retrieval,
* queue for review,
* require more evidence,
* reject admission,
* or mark memory as untrusted.

Do not silently admit provenance-free memory.

---

## MVP-B Scope

MVP-B should include:

1. source type,
2. source reference,
3. run reference,
4. evidence reference where available,
5. admission decision reference,
6. confidence,
7. sensitivity.

---

## Fitness Checks

Memory provenance is healthy when:

1. memory has source references,
2. memory links to admission decision,
3. important memory links to evidence,
4. confidence reflects source quality,
5. missing provenance restricts use,
6. reviewers can trace memory back to origin.

---

## North Star

Memory Provenance exists so Aegis can remember with accountability.
