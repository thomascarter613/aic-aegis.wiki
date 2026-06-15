Policy Decision Records define what must be recorded for every policy decision.

---

## Purpose

Aegis must be able to explain policy decisions after the fact.

A decision without a record cannot support audit, evidence, debugging, or trust.

---

## Required Fields

| Field                | Purpose                         |
| -------------------- | ------------------------------- |
| `policy_decision_id` | Unique decision ID              |
| `tenant_id`          | Tenant scope                    |
| `run_id`             | Related run                     |
| `trace_id`           | Trace reference                 |
| `actor`              | User, agent, system, or service |
| `checkpoint`         | Where decision occurred         |
| `decision`           | allow, deny, approval, etc.     |
| `reason`             | Human-readable reason           |
| `policy_id`          | Policy identifier               |
| `policy_version`     | Policy version                  |
| `created_at`         | Timestamp                       |

---

## Recommended Fields

* input reference,
* input hash,
* risk class,
* tool ID,
* memory ID,
* evidence pack ID,
* approval request ID,
* redaction details,
* error details.

---

## Evidence Requirement

Evidence Packs should reference relevant policy decisions.

This helps reviewers understand:

* what was checked,
* what decision was made,
* why it was made,
* what happened afterward.

---

## MVP Scope

MVP-A should record policy decisions for tool proposals.

---

## North Star

Policy Decision Records make governance explainable.
