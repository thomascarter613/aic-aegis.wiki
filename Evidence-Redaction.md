How evidence exports avoid leaking sensitive data.

---

## Purpose

Evidence Redaction ensures that Evidence Packs and exports do not leak sensitive information.

---

## What May Need Redaction

* personal data,
* customer confidential data,
* secrets,
* access tokens,
* internal-only notes,
* restricted records,
* raw tool results,
* unnecessary prompt context.

---

## Redaction Rule

Evidence should explain that redaction occurred without exposing the redacted value.

---

## Redaction Metadata

A redaction record may include:

* evidence pack ID,
* run ID,
* field redacted,
* category,
* policy decision ID,
* reason,
* timestamp.

---

## MVP Scope

MVP-A should use synthetic data to reduce redaction risk.

MVP-B should add basic evidence redaction metadata.

---

## North Star

Evidence Redaction lets Aegis prove what happened without leaking what should remain protected.
