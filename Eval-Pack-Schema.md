Grouping evals by workflow, version, feature, or risk.

---

## Purpose

An Eval Pack groups eval cases into a reusable test suite.

---

## Eval Pack Fields

| Field           | Purpose                   |
| --------------- | ------------------------- |
| `eval_pack_id`  | Unique pack ID            |
| `name`          | Human-readable name       |
| `workflow_id`   | Related workflow          |
| `version`       | Pack version              |
| `eval_case_ids` | Included cases            |
| `risk_area`     | Main risk category        |
| `status`        | Draft, active, deprecated |
| `created_at`    | Timestamp                 |

---

## Pack Types

Eval packs may cover:

* golden workflow,
* tool safety,
* memory correctness,
* policy compliance,
* evidence completeness,
* output usefulness,
* regression scenarios.

---

## MVP Scope

MVP-A may have one basic eval case.

MVP-B should introduce an Eval Pack for the Golden Workflow.

---

## North Star

Eval Packs let Aegis test groups of risks consistently.
