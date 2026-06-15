Memory records and memory candidates.

---

## Purpose

Memory Schema defines how Aegis stores governed memory and proposed memory.

---

## Memory Record

Required fields:

* `memory_id`,
* `tenant_id`,
* `memory_type`,
* `subject`,
* `content`,
* `source_type`,
* `source_ref`,
* `confidence`,
* `sensitivity`,
* `status`,
* `admission_decision_id`,
* `created_at`.

---

## Memory Candidate

Required fields:

* `memory_candidate_id`,
* `tenant_id`,
* `run_id`,
* `trace_id`,
* `proposed_by`,
* `memory_type`,
* `subject`,
* `proposed_content`,
* `source_ref`,
* `confidence`,
* `sensitivity`,
* `status`.

---

## North Star

Memory Schema ensures memory is proposed, admitted, and governed.
