Overview of the seven Aegis planes.

---

## Purpose

Aegis is organized around seven core planes.

Each plane owns a major responsibility required to make AI work trustworthy in real business environments.

The MVP should build a thin vertical slice through all planes rather than deeply implementing one plane in isolation.

---

## Seven Planes

| Plane                               | Purpose                                                 |
| ----------------------------------- | ------------------------------------------------------- |
| Agent Runtime Plane                 | Creates and executes governed runs                      |
| Memory Plane                        | Governs what AI remembers and retrieves                 |
| Tool Governance Plane               | Brokers and governs tool execution                      |
| Policy and Safety Plane             | Enforces runtime safety and policy decisions            |
| Evaluation Plane                    | Scores behavior and protects promotion                  |
| Evidence and Audit Plane            | Produces proof of what happened                         |
| Learning and Business Outcome Plane | Converts feedback into improvement and measurable value |

---

## 1. Agent Runtime Plane

The Agent Runtime Plane owns the lifecycle of governed runs.

Responsibilities:

* create run envelope,
* assign run identity,
* manage run state,
* append run events,
* orchestrate model calls,
* route tool proposals,
* handle retries and failures,
* coordinate evidence generation,
* complete or fail runs.

MVP capabilities:

* create run,
* record events,
* call mock model,
* route tool proposals,
* complete run.

---

## 2. Memory Plane

The Memory Plane governs AI memory.

Responsibilities:

* working memory,
* episodic memory,
* semantic memory,
* procedural memory,
* evaluative memory,
* memory candidates,
* memory admission,
* memory correction,
* memory supersession,
* memory expiration,
* governed retrieval.

MVP capabilities:

* memory candidate shape,
* basic governed retrieval,
* Memory Admission Gate in MVP-B.

---

## 3. Tool Governance Plane

The Tool Governance Plane controls tool use.

Responsibilities:

* tool registry,
* tool manifests,
* tool risk classes,
* tool proposal validation,
* schema validation,
* Tool Broker decisions,
* approval requirements,
* tool execution,
* result filtering,
* audit records.

MVP capabilities:

* synthetic tool registry,
* tool proposal flow,
* Tool Broker,
* deny or approval-gate `email.send`.

---

## 4. Policy and Safety Plane

The Policy and Safety Plane makes runtime decisions.

Responsibilities:

* policy checkpoints,
* policy decisions,
* data classification,
* allow/deny/approval decisions,
* redaction,
* sanitization,
* escalation,
* fail-closed rules.

MVP capabilities:

* policy decision interface,
* mock or OPA-backed adapter,
* allow/deny/require approval for tool proposals.

---

## 5. Evaluation Plane

The Evaluation Plane scores AI behavior.

Responsibilities:

* eval cases,
* eval packs,
* eval runs,
* eval results,
* regression checks,
* promotion gates,
* safety scoring,
* usefulness scoring,
* evidence completeness scoring.

MVP capabilities:

* basic eval for golden workflow,
* attach eval result to run/evidence.

---

## 6. Evidence and Audit Plane

The Evidence and Audit Plane produces proof.

Responsibilities:

* Evidence Pack generation,
* evidence schema,
* run timeline,
* policy decision refs,
* tool decision refs,
* memory refs,
* approval refs,
* eval refs,
* outcome refs,
* export formats,
* redaction.

MVP capabilities:

* Evidence Level 2 Pack,
* run timeline,
* operational evidence.

---

## 7. Learning and Business Outcome Plane

The Learning and Business Outcome Plane connects AI work to improvement and value.

Responsibilities:

* feedback records,
* failure classification,
* memory candidates from feedback,
* eval case generation,
* business outcome records,
* estimated vs verified outcomes,
* improvement recommendations.

MVP capabilities:

* feedback capture,
* basic outcome record,
* risk-prevented outcome,
* time-saved estimate.

---

## Plane Interaction

```text
Runtime
  -> Memory
  -> Policy
  -> Model
  -> Tool Governance
  -> Evidence
  -> Evaluation
  -> Feedback
  -> Outcome
```

The planes should work together through clean application boundaries.

They are logical boundaries first.

They do not all need to be separate services in the MVP.

---

## Plane Design Rule

Each plane should answer:

1. What does it own?
2. What does it not own?
3. What events does it emit?
4. What schemas does it define?
5. What policies apply?
6. What evidence does it produce?
7. What tests prove it works?

---

## MVP Plane Coverage

The MVP should touch all planes minimally:

| Plane           | MVP Coverage                 |
| --------------- | ---------------------------- |
| Runtime         | run envelope and events      |
| Memory          | candidate or basic retrieval |
| Tool Governance | brokered tool proposal       |
| Policy          | allow/deny/approval decision |
| Evaluation      | basic eval result            |
| Evidence        | Evidence Pack                |
| Outcome         | basic outcome record         |

---

## North Star

The seven planes exist to make AI work governable, observable, auditable, correctable, and measurable.
