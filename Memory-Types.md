# Memory Types

Working, episodic, semantic, procedural, and evaluative memory.

---

## Purpose

This page defines the major memory types Aegis may support.

Different kinds of memory have different risks, lifecycles, retrieval rules, and admission requirements.

Aegis should not treat all memory as the same.

---

## Memory Type Overview

| Memory Type       | Description                                          |
| ----------------- | ---------------------------------------------------- |
| Working Memory    | Short-lived context for a single run                 |
| Episodic Memory   | Memory of specific events or interactions            |
| Semantic Memory   | Facts, entities, concepts, and relationships         |
| Procedural Memory | Process, workflow, and how-to knowledge              |
| Evaluative Memory | Lessons from evals, feedback, failures, and outcomes |

---

## Working Memory

Working Memory is temporary context used during a single run.

Examples:

* current user request,
* intermediate reasoning state,
* temporary task notes,
* current tool result summary,
* current approval status.

Working Memory should usually not persist beyond the run unless it becomes a Memory Candidate.

### Rules

* short-lived by default,
* scoped to a run,
* should not become durable automatically,
* may be referenced in evidence if relevant.

---

## Episodic Memory

Episodic Memory records specific events or interactions.

Examples:

* prior customer conversation,
* previous support issue,
* last sales follow-up,
* prior approval decision,
* historical workflow result.

### Rules

* should include source,
* should include timestamp,
* should include tenant scope,
* should include evidence reference where possible,
* may expire or be superseded.

---

## Semantic Memory

Semantic Memory stores facts, concepts, relationships, and stable knowledge.

Examples:

* customer prefers email follow-up,
* account is in HVAC industry,
* tenant has policy requiring approval before external send,
* product category is AI Reliability Control Plane.

### Rules

* must include confidence,
* must include provenance,
* must be correctable,
* should not be admitted from model output without review or rule-based admission.

---

## Procedural Memory

Procedural Memory stores how work should be done.

Examples:

* preferred sales follow-up process,
* escalation process,
* evidence generation checklist,
* customer onboarding sequence,
* approval routing procedure.

### Rules

* should be versioned when possible,
* should be tied to workflows,
* should be evaluated before promotion,
* should not contradict policy.

---

## Evaluative Memory

Evaluative Memory stores lessons from evals, feedback, failures, and outcomes.

Examples:

* this prompt version failed safety eval,
* users rated this draft style highly,
* `email.send` proposals require stricter review,
* workflow version 0.2 improved evidence completeness.

### Rules

* should link to eval results,
* should link to feedback,
* should link to outcomes,
* should support improvement loops,
* should not automatically change production behavior without promotion.

---

## Memory Type Risk

| Memory Type | Risk Level     | Reason                                                    |
| ----------- | -------------- | --------------------------------------------------------- |
| Working     | Low to medium  | Usually temporary but may contain sensitive data          |
| Episodic    | Medium         | May include personal or customer-specific events          |
| Semantic    | Medium to high | Incorrect facts can persist and influence future behavior |
| Procedural  | High           | Can change how the system behaves                         |
| Evaluative  | Medium         | Can influence future improvements and promotion decisions |

---

## Memory Type and Admission

Not all memory types require the same admission process.

| Memory Type | Admission Requirement                           |
| ----------- | ----------------------------------------------- |
| Working     | Usually no durable admission                    |
| Episodic    | Admission required if durable                   |
| Semantic    | Admission required                              |
| Procedural  | Strong admission and review required            |
| Evaluative  | Admission with evidence/eval/feedback reference |

---

## Memory Type and Evidence

Evidence should show when a memory type influenced a run.

Examples:

* episodic memory used in customer summary,
* semantic memory used to personalize output,
* procedural memory used to choose workflow steps,
* evaluative memory used to avoid prior failure.

---

## MVP Scope

MVP-A may only need:

* Working Memory,
* Memory Candidate concept.

MVP-B should add:

* basic Episodic Memory,
* basic Semantic Memory,
* basic Evaluative Memory from feedback/evals.

Procedural Memory can mature later with workflow versioning.

---

## North Star

Memory types help Aegis remember the right things in the right way under the right controls.
