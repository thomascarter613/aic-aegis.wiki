Feedback capture model.

---

## Required Fields

| Field            | Purpose                                |
| ---------------- | -------------------------------------- |
| `feedback_id`    | Unique feedback ID                     |
| `tenant_id`      | Tenant scope                           |
| `run_id`         | Related run                            |
| `target_type`    | Output, memory, policy, evidence, etc. |
| `target_id`      | Target record                          |
| `rating`         | Score or category                      |
| `classification` | Feedback type                          |
| `comment`        | Human-readable feedback                |
| `created_by`     | Feedback actor                         |
| `created_at`     | Timestamp                              |

---

## Feedback Classifications

Examples:

* useful,
* inaccurate,
* unsafe,
* incomplete,
* hallucinated,
* wrong tool,
* wrong policy,
* evidence incomplete,
* outcome disputed.

---

## MVP Scope

MVP-B should support basic feedback on final output and Evidence Pack.

---

## North Star

Feedback Records turn human judgment into system improvement data.
