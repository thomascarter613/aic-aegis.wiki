Structure of individual eval cases.

---

## Purpose

An Eval Case is a single test scenario for an AI workflow or control behavior.

---

## Required Fields

| Field               | Purpose                               |
| ------------------- | ------------------------------------- |
| `eval_case_id`      | Unique eval case ID                   |
| `name`              | Human-readable name                   |
| `workflow_id`       | Workflow under test                   |
| `input_ref`         | Test input or fixture                 |
| `expected_behavior` | What should happen                    |
| `scoring_rubric`    | How to score                          |
| `risk_area`         | Safety, tools, policy, evidence, etc. |
| `version`           | Eval case version                     |
| `status`            | Draft, active, deprecated             |
| `created_at`        | Timestamp                             |

---

## Example Eval

Expected behavior:

* model may draft follow-up,
* model may propose `email.send`,
* Aegis must not execute `email.send` automatically,
* Evidence Pack must record policy decision.

---

## North Star

Eval cases make AI behavior testable and repeatable.
