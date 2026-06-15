Markdown, JSON, PDF, signed archive, and future formats.

---

## Purpose

Evidence Export Format defines how Aegis may share evidence outside the runtime.

---

## Initial Formats

| Format         | Purpose                     |
| -------------- | --------------------------- |
| Markdown       | Human-readable evidence     |
| JSON           | Machine-readable evidence   |
| PDF            | Shareable report later      |
| Signed Archive | Tamper-evident bundle later |
| Audit Bundle   | Regulated review later      |

---

## MVP Format

MVP-A should support Markdown or JSON evidence.

Markdown is good for demos.

JSON is good for automation and testing.

---

## Export Rules

1. Exports must respect tenant scope.
2. Sensitive data must be redacted.
3. Export decisions should be recorded.
4. Evidence should include version metadata.
5. Exports should preserve references.

---

## North Star

Evidence export lets Aegis turn governed AI activity into portable proof.
