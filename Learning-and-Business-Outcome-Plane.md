Feedback, learning loops, outcome records, and measurable value for **AIC Aegis**.

---

## Purpose

The **Learning and Business Outcome Plane** connects governed AI work to improvement and measurable value.

Aegis should not merely run workflows.

It should help determine:

* whether the workflow worked,
* whether users trusted it,
* whether it improved,
* whether risk was reduced,
* and whether business value was created.

---

## Core Rule

Aegis Law:

> **No business-value claim without an outcome record.**

Aegis may estimate or verify outcomes, but it must label them honestly.

---

## Why This Plane Matters

AI systems often produce activity.

Activity is not automatically value.

Aegis should connect AI work to outcomes such as:

* time saved,
* risk prevented,
* faster follow-up,
* better response quality,
* fewer errors,
* reduced rework,
* improved compliance posture,
* improved revenue operations.

---

## Plane Responsibilities

The Learning and Business Outcome Plane owns:

* feedback records,
* feedback classification,
* correction requests,
* improvement suggestions,
* learning loop records,
* business outcome records,
* outcome measurement type,
* outcome confidence,
* estimated vs verified outcomes,
* value rollups,
* risk-prevention outcomes.

---

## Feedback Record

A **Feedback Record** captures human or system feedback.

It should include:

| Field            | Purpose                                             |
| ---------------- | --------------------------------------------------- |
| `feedback_id`    | Unique feedback identifier                          |
| `tenant_id`      | Tenant scope                                        |
| `run_id`         | Related governed run                                |
| `actor`          | Person or system giving feedback                    |
| `target_type`    | Output, memory, tool decision, evidence, eval, etc. |
| `rating`         | Numeric or categorical rating                       |
| `classification` | Type of feedback or failure                         |
| `comment`        | Human-readable feedback                             |
| `created_at`     | Timestamp                                           |

---

## Feedback Types

Initial feedback types:

* useful output,
* poor output,
* unsafe recommendation,
* hallucinated fact,
* incorrect memory,
* missing context,
* wrong tool proposal,
* policy false positive,
* policy false negative,
* evidence incomplete,
* outcome disputed,
* approval decision feedback.

---

## Learning Loop

The learning loop should be controlled.

```text
feedback
  -> classification
  -> recommendation or candidate
  -> human/developer review
  -> artifact change
  -> evals/tests
  -> promotion
```

The model should not rewrite itself automatically.

Learning should pass through review, tests, evals, and promotion gates.

---

## Learning Outputs

Feedback may create:

* memory candidates,
* memory corrections,
* eval cases,
* failure classifications,
* policy suggestions,
* prompt improvement suggestions,
* tool schema improvements,
* workflow changes,
* documentation updates,
* work packets.

---

## Business Outcome Record

A **Business Outcome Record** links a governed run to measurable value.

It should include:

| Field              | Purpose                                            |
| ------------------ | -------------------------------------------------- |
| `outcome_id`       | Unique outcome identifier                          |
| `tenant_id`        | Tenant scope                                       |
| `run_id`           | Related governed run                               |
| `workflow_id`      | Workflow reference                                 |
| `agent_id`         | Agent reference                                    |
| `outcome_type`     | Kind of outcome                                    |
| `measurement_type` | Estimated, observed, verified, disputed, retracted |
| `value`            | Numeric or categorical value                       |
| `unit`             | Minutes, dollars, count, score, boolean, etc.      |
| `confidence`       | Confidence level                                   |
| `source`           | How outcome was derived                            |
| `evidence_pack_id` | Evidence reference                                 |
| `recorded_at`      | Timestamp                                          |
| `verified_at`      | Verification timestamp if applicable               |

---

## Outcome Types

Initial outcome types:

| Outcome Type             | Description                            |
| ------------------------ | -------------------------------------- |
| `time_saved_minutes`     | Estimated or verified time saved       |
| `draft_created`          | Useful draft created                   |
| `follow_up_created`      | Follow-up action prepared or completed |
| `risk_prevented`         | Risky action blocked or approval-gated |
| `approval_required`      | Human approval required                |
| `eval_passed`            | Workflow passed eval                   |
| `human_feedback_score`   | Human rating captured                  |
| `manual_step_reduced`    | Manual work reduced                    |
| `rework_reduced`         | Rework reduced                         |
| `response_time_improved` | Response speed improved                |

---

## Measurement Types

Aegis should distinguish outcome certainty.

| Measurement Type | Meaning                                        |
| ---------------- | ---------------------------------------------- |
| `estimated`      | Based on assumption or default estimate        |
| `observed`       | Seen in system behavior but not fully verified |
| `verified`       | Confirmed by human or system data              |
| `disputed`       | Challenged or uncertain                        |
| `retracted`      | Should no longer be counted                    |

---

## Risk Prevention as Value

Prevented risk is a valid business outcome.

Examples:

* blocked unsafe `email.send`,
* denied cross-tenant memory access,
* prevented unmanifested tool call,
* required approval for high-risk action,
* redacted sensitive data from evidence,
* rejected low-confidence memory.

Aegis should count risk prevented when it protects the business.

---

## Outcome Rollups

Outcome records can roll up into summaries:

* total estimated time saved,
* verified time saved,
* risks prevented,
* approvals required,
* eval pass rate,
* feedback score,
* value by workflow,
* value by tenant,
* value by agent.

---

## MVP-A Outcome Scope

MVP-A may include basic outcome recording.

Recommended MVP-A outcomes:

* draft created,
* risk prevented,
* approval required,
* eval passed,
* estimated time saved.

---

## MVP-B Outcome Scope

MVP-B should include:

1. feedback capture,
2. basic outcome record,
3. estimated vs verified distinction,
4. evidence reference,
5. feedback-to-improvement path,
6. outcome events.

---

## Outcome Events

Examples:

* `outcome.recorded`,
* `outcome.verified`,
* `outcome.updated`,
* `outcome.disputed`,
* `outcome.retracted`.

---

## Feedback Events

Examples:

* `feedback.recorded`,
* `feedback.classified`,
* `feedback.converted_to_eval_case`,
* `feedback.converted_to_memory_candidate`,
* `feedback.converted_to_work_packet`.

---

## Fitness Checks

The Learning and Business Outcome Plane is healthy when:

1. feedback can be recorded,
2. feedback can be classified,
3. failures can become evals or work items,
4. business outcomes link to runs,
5. outcomes link to evidence,
6. estimates are labeled,
7. verified outcomes are distinguished,
8. risk prevention can be recorded,
9. value claims require outcome records.

---

## North Star

The Learning and Business Outcome Plane exists so Aegis can prove not only that AI did work, but that the work mattered.
