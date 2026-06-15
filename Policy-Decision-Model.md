The Policy Decision Model defines the standard decision values returned by Aegis policy checks.

---

## Decision Values

| Decision           | Meaning                               |
| ------------------ | ------------------------------------- |
| `allow`            | The requested action may proceed      |
| `deny`             | The requested action must not proceed |
| `require_approval` | The action must pause until approval  |
| `sanitize`         | Data must be transformed before use   |
| `redact`           | Sensitive data must be removed        |
| `escalate`         | Higher review is required             |
| `defer`            | Decision should be postponed          |

---

## Required Decision Fields

A policy decision should include:

* decision ID,
* tenant ID,
* run ID when applicable,
* trace ID when applicable,
* actor,
* checkpoint,
* decision value,
* reason,
* policy ID,
* policy version,
* timestamp.

---

## Policy Decision Rule

Aegis must not silently make sensitive decisions.

Every sensitive action should have a policy decision record.

---

## Examples

| Scenario                              | Decision           |
| ------------------------------------- | ------------------ |
| Read synthetic CRM contact            | `allow`            |
| Create email draft                    | `allow`            |
| Send customer email                   | `require_approval` |
| Access cross-tenant memory            | `deny`             |
| Export evidence with sensitive fields | `redact`           |
| Policy unavailable for high-risk tool | `deny` or `defer`  |

---

## North Star

The Policy Decision Model gives Aegis a consistent language for runtime control.
