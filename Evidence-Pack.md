What an Evidence Pack contains.

---

## Purpose

An Evidence Pack is a structured trust artifact for one governed run.

It explains what happened and why.

---

## Evidence Pack Contents

An Evidence Pack should include:

* run identity,
* request summary,
* workflow and agent,
* timeline,
* model call summary,
* memory references,
* tool proposals,
* policy decisions,
* approval records,
* tool execution or denial,
* output summary,
* eval results,
* feedback records,
* business outcomes,
* evidence completeness notes.

---

## Required MVP Fields

MVP-A Evidence Pack should include:

| Field              | Purpose                    |
| ------------------ | -------------------------- |
| `evidence_pack_id` | Unique evidence ID         |
| `tenant_id`        | Tenant scope               |
| `run_id`           | Run reference              |
| `trace_id`         | Trace reference            |
| `summary`          | Human-readable explanation |
| `timeline`         | Ordered important events   |
| `policy_decisions` | Policy references          |
| `tool_decisions`   | Tool proposal outcomes     |
| `output_ref`       | Final output reference     |
| `generated_at`     | Timestamp                  |

---

## Evidence Pack Rule

Evidence should be understandable by a human reviewer.

Raw logs alone are not enough.

---

## North Star

An Evidence Pack lets Aegis prove what AI did, what it did not do, and why.
