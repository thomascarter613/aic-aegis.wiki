TTLs, lifecycle rules, archival, and deletion.

---

## Purpose

Memory should not always last forever.

Memory Expiration defines how Aegis handles time-to-live, lifecycle rules, archival, and deletion.

Aegis needs expiration because memory can become stale, sensitive, irrelevant, or unsafe.

---

## Core Principle

> Durable memory should have a lifecycle.

Some memory should last a long time.

Some memory should expire quickly.

Some memory should be archived.

Some memory should be deleted.

The lifecycle should be explicit.

---

## Why Expiration Matters

Memory expiration helps prevent:

* stale facts,
* outdated customer preferences,
* over-retention of sensitive data,
* privacy risk,
* policy violations,
* incorrect future behavior,
* evidence clutter,
* unnecessary storage growth.

---

## Lifecycle Statuses

Initial memory lifecycle statuses:

| Status              | Meaning                                |
| ------------------- | -------------------------------------- |
| `active`            | Eligible for retrieval                 |
| `low_confidence`    | Restricted retrieval                   |
| `queued_for_review` | Awaiting admission/review              |
| `superseded`        | Replaced by newer memory               |
| `expired`           | No longer active                       |
| `archived`          | Preserved but not normally retrievable |
| `deleted`           | Removed according to deletion rules    |

---

## Expiration Fields

Memory Records should support:

| Field                 | Purpose                             |
| --------------------- | ----------------------------------- |
| `created_at`          | When memory was created             |
| `updated_at`          | Last updated time                   |
| `expires_at`          | When memory should expire           |
| `expired_at`          | When memory actually expired        |
| `expiration_reason`   | Why memory expired                  |
| `retention_policy_id` | Policy controlling retention        |
| `archived_at`         | Archive timestamp                   |
| `deleted_at`          | Deletion timestamp where applicable |

---

## TTL Rules

TTL means time-to-live.

Possible TTL examples:

| Memory Type       | Possible TTL                              |
| ----------------- | ----------------------------------------- |
| Working Memory    | End of run                                |
| Episodic Memory   | 30-365 days depending on policy           |
| Semantic Memory   | Until superseded or expired               |
| Procedural Memory | Version-controlled, expire on replacement |
| Evaluative Memory | Retain while relevant to workflow version |

Actual TTLs should be policy-driven.

---

## Sensitivity-Based Expiration

Sensitive memory should usually have stricter expiration rules.

Example defaults:

| Sensitivity    | Expiration Guidance                   |
| -------------- | ------------------------------------- |
| `public`       | Long-lived if useful                  |
| `internal`     | Moderate retention                    |
| `confidential` | Limited retention                     |
| `sensitive`    | Shorter retention and stricter review |
| `restricted`   | Deny or tightly controlled retention  |

---

## Expiration Flow

```text
memory active
  -> expiration date reached or policy changes
  -> expiration job/check runs
  -> memory marked expired
  -> memory.expired event recorded
  -> retrieval excludes expired memory
  -> evidence/history preserved according to retention policy
```

---

## Archival

Archived memory is preserved but not normally retrieved.

Archival may be used when:

* memory is historically important,
* evidence requires retention,
* audit trail depends on it,
* memory is no longer operationally active.

Archived memory should not influence normal model behavior.

---

## Deletion

Deletion may be needed for:

* privacy requirements,
* tenant deletion,
* user request,
* policy requirement,
* legal requirement,
* erroneous sensitive data capture.

Deletion should be handled carefully so audit integrity is preserved where required.

---

## Expiration Events

Examples:

* `memory.expiration_scheduled`,
* `memory.expired`,
* `memory.archived`,
* `memory.deleted`,
* `memory.retention_policy_changed`.

---

## Retrieval Impact

Expired, archived, deleted, and superseded memory should not be retrieved by default.

Default retrieval eligibility:

| Status              | Eligible by Default |
| ------------------- | ------------------- |
| `active`            | Yes                 |
| `low_confidence`    | Restricted          |
| `queued_for_review` | No                  |
| `superseded`        | No                  |
| `expired`           | No                  |
| `archived`          | No                  |
| `deleted`           | No                  |

---

## MVP-B Scope

MVP-B should include:

1. `expires_at`,
2. `status`,
3. ability to mark memory expired,
4. retrieval excluding expired memory,
5. `memory.expired` event.

Archival and deletion may mature later.

---

## Fitness Checks

Memory expiration is healthy when:

1. memory can expire,
2. expired memory is not retrieved by default,
3. sensitive memory can have stricter TTL,
4. expiration is recorded,
5. supersession and expiration are distinct,
6. retention rules are documented,
7. deletion does not silently break audit expectations.

---

## North Star

Memory expiration exists so Aegis remembers usefully without remembering unsafely forever.
