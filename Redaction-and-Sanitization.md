How sensitive data is handled.

---

## Purpose

Redaction and sanitization prevent sensitive data from leaking into model prompts, outputs, tool results, logs, evidence, or exports.

---

## Definitions

| Term          | Meaning                                       |
| ------------- | --------------------------------------------- |
| Redaction     | Removing sensitive data                       |
| Sanitization  | Transforming data to reduce risk              |
| Masking       | Hiding part of a value                        |
| Filtering     | Removing fields or records                    |
| Summarization | Returning a safer summary instead of raw data |

---

## When to Redact

Aegis may redact:

* secrets,
* tokens,
* credentials,
* personal identifiers,
* customer confidential data,
* restricted business data,
* irrelevant records,
* cross-tenant data.

---

## Redaction Locations

Redaction may happen before:

* prompt assembly,
* model call,
* tool result reuse,
* output release,
* evidence generation,
* evidence export,
* logging,
* telemetry.

---

## MVP Scope

MVP-A should avoid sensitive data by using synthetic data.

MVP-B should introduce basic evidence and memory redaction behavior.

---

## Evidence Rule

Evidence should show that redaction occurred without exposing what was removed.

---

## North Star

Redaction and sanitization let Aegis remain useful without leaking sensitive information.
