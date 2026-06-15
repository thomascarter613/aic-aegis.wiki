Run envelope and run events.

---

## Purpose

The Run Schema defines governed run records and run events.

---

## Run Fields

Required:

* `run_id`,
* `tenant_id`,
* `agent_id`,
* `workflow_id`,
* `trace_id`,
* `status`,
* `created_at`,
* `updated_at`.

Recommended:

* request reference,
* model call refs,
* memory refs,
* tool refs,
* policy refs,
* approval refs,
* evidence pack ID,
* eval refs,
* feedback refs,
* outcome refs.

---

## Run Event Fields

Required:

* `event_id`,
* `event_type`,
* `event_version`,
* `tenant_id`,
* `run_id`,
* `trace_id`,
* `actor`,
* `occurred_at`,
* `payload`.

---

## North Star

Run Schema lets Aegis reconstruct governed AI work.
