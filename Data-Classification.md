Public, internal, confidential, sensitive, restricted.

---

## Purpose

Data Classification defines how Aegis labels data so policy can decide how it may be used.

Classification affects memory, tool use, prompt assembly, output release, evidence export, and retention.

---

## Classification Levels

| Level          | Meaning                        |
| -------------- | ------------------------------ |
| `public`       | Safe for broad use             |
| `internal`     | Internal business information  |
| `confidential` | Sensitive business information |
| `sensitive`    | Requires special handling      |
| `restricted`   | Highest protection level       |

---

## Classification Usage

Aegis should use classification when deciding:

* whether memory can be retrieved,
* whether context can enter a prompt,
* whether a tool can access data,
* whether output can be released,
* whether evidence must be redacted,
* how long data should be retained.

---

## MVP Scope

MVP-A may use simple classifications:

* `internal`,
* `sensitive`,
* `restricted`.

MVP-B should apply classification to memory and evidence.

---

## Rules

1. Restricted data is denied by default.
2. Sensitive data requires policy checks.
3. Evidence export must respect classification.
4. Tool results should be classified before reuse.
5. Memory records should include sensitivity.

---

## North Star

Data Classification lets Aegis handle information according to risk.
