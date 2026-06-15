How incorrect memory gets fixed or replaced.

---

## Purpose

Aegis memory must be correctable.

AI memory can become wrong, stale, incomplete, or contradicted by better evidence.

Correction and supersession define how Aegis fixes memory without hiding history.

---

## Core Principle

> Memory must be correctable, not magically overwritten.

Aegis should preserve enough history to explain:

* what changed,
* why it changed,
* who changed it,
* what evidence supported the change,
* what older memory was replaced.

---

## Correction vs Supersession

| Concept      | Meaning                                          |
| ------------ | ------------------------------------------------ |
| Correction   | Fixing an inaccurate or incomplete memory        |
| Supersession | Replacing old memory with newer or better memory |

Correction is about fixing.

Supersession is about replacement.

Both should be auditable.

---

## When Correction Is Needed

Correction may be needed when:

* user disputes memory,
* feedback identifies error,
* evidence contradicts memory,
* eval fails due to memory issue,
* tool result proves memory stale,
* policy changes,
* customer preference changes,
* memory was admitted with low confidence.

---

## When Supersession Is Needed

Supersession may be needed when:

* newer information replaces older information,
* customer preference changes,
* workflow procedure changes,
* policy version changes,
* eval results invalidate older guidance,
* memory is outdated but should remain historically visible.

---

## Correction Flow

```text
memory issue reported
  -> correction request created
  -> related memory reviewed
  -> evidence checked
  -> policy checked if needed
  -> corrected memory created or updated
  -> correction event recorded
  -> evidence updated
```

---

## Supersession Flow

```text
new memory candidate proposed
  -> conflict with existing memory detected
  -> Admission Gate reviews
  -> new memory admitted
  -> old memory marked superseded
  -> supersession links recorded
  -> memory.superseded event emitted
  -> evidence updated
```

---

## Correction Request

A correction request should include:

| Field                   | Purpose                            |
| ----------------------- | ---------------------------------- |
| `correction_request_id` | Unique request ID                  |
| `tenant_id`             | Tenant scope                       |
| `memory_id`             | Memory being challenged            |
| `reported_by`           | User, system, eval, feedback       |
| `reason`                | Why correction is needed           |
| `proposed_correction`   | Suggested fix                      |
| `evidence_refs`         | Supporting evidence                |
| `status`                | Open, accepted, rejected, resolved |
| `created_at`            | Timestamp                          |

---

## Supersession Fields

A Memory Record may include:

| Field                     | Purpose                                |
| ------------------------- | -------------------------------------- |
| `supersedes_memory_id`    | Older memory replaced by this record   |
| `superseded_by_memory_id` | Newer memory that replaced this record |
| `supersession_reason`     | Why replacement occurred               |
| `superseded_at`           | Timestamp                              |
| `superseded_by`           | Actor or system                        |

---

## Correction Events

Examples:

* `memory.correction_requested`,
* `memory.corrected`,
* `memory.correction_rejected`,
* `memory.superseded`,
* `memory.conflict_detected`.

---

## Evidence Requirements

Evidence should show:

* original memory,
* correction or supersession reason,
* source of new information,
* reviewer or system decision,
* related run or feedback,
* admission decision if applicable.

---

## Retrieval Impact

Corrected or superseded memory should affect retrieval.

Default behavior:

* corrected memory may remain active,
* superseded memory should not be retrieved by default,
* expired memory should not be retrieved,
* correction history should remain auditable.

---

## MVP-B Scope

MVP-B should support basic supersession.

Minimal implementation:

1. memory can be marked `superseded`,
2. new memory can reference old memory,
3. old memory can reference replacement,
4. event is recorded,
5. evidence can include supersession note.

Correction request workflow can mature later.

---

## Fitness Checks

Correction and supersession are healthy when:

1. users can challenge memory,
2. memory can be corrected,
3. memory can be superseded,
4. old memory is not silently deleted,
5. retrieval excludes superseded memory by default,
6. correction/supersession events are recorded,
7. evidence explains the change.

---

## North Star

Memory correction and supersession exist so Aegis can learn without preserving mistakes forever.
