Evidence packs, audit trails, trust artifacts, and evidence export for **AIC Aegis**.

---

## Purpose

The **Evidence and Audit Plane** produces proof of what happened during AI work.

Aegis treats evidence as a first-class product feature.

Evidence is not merely logging.

Evidence should explain governed AI work in a way humans can understand, review, debug, audit, and trust.

---

## Core Rule

Aegis Law:

> **No evidence-free governed run.**

A governed run must produce evidence or record why evidence is incomplete.

---

## Why Evidence Matters

Without evidence, AI work becomes difficult to trust.

A business needs to know:

* who requested work,
* what the AI was asked to do,
* which agent or workflow ran,
* what memory was used,
* what model was called,
* what tools were proposed,
* what policy decisions occurred,
* what was allowed or denied,
* what output was produced,
* what approvals occurred,
* what evals ran,
* what outcome resulted.

Evidence makes AI work reviewable.

---

## Evidence Plane Responsibilities

The Evidence and Audit Plane owns:

* Evidence Pack schema,
* Evidence Pack generation,
* evidence levels,
* run summaries,
* run timelines,
* model call references,
* tool call references,
* policy decision references,
* approval references,
* memory references,
* eval references,
* feedback references,
* outcome references,
* evidence redaction,
* evidence export,
* trust artifacts.

---

## Evidence Pack

An **Evidence Pack** is a structured trust artifact for a governed run.

It should answer:

1. Who requested the work?
2. What was requested?
3. Which workflow ran?
4. Which agent handled it?
5. What memory or context was used?
6. What model was called?
7. What tools were proposed?
8. Which tools were allowed, denied, or approval-gated?
9. What policy decisions occurred?
10. What approvals occurred?
11. What output was produced?
12. What evals ran?
13. What feedback was captured?
14. What business outcome was recorded?

---

## Evidence Levels

| Level | Name            | Description                                           |
| ----- | --------------- | ----------------------------------------------------- |
| 0     | None            | No evidence                                           |
| 1     | Basic           | Run ID, input reference, output reference, timestamps |
| 2     | Operational     | Events, model calls, tool calls, policy decisions     |
| 3     | Governance      | Approvals, memory refs, evals, redaction, outcomes    |
| 4     | Audit-grade     | Hashes, signed exports, immutable retention           |
| 5     | Regulated-grade | Legal hold, WORM retention, external attestations     |

MVP target:

> **Evidence Level 2 — Operational Evidence**

---

## Audit Trail

An audit trail connects the events and records of a governed run.

It may include:

* run events,
* model calls,
* memory retrieval,
* tool proposals,
* policy decisions,
* approvals,
* tool results,
* evidence generation,
* eval results,
* feedback records,
* outcome records.

---

## Trust Artifacts

Trust artifacts include:

* Evidence Packs,
* policy decision records,
* approval records,
* eval reports,
* memory provenance records,
* run timelines,
* outcome records,
* audit exports.

These artifacts help stakeholders trust the system.

---

## Evidence Export

Evidence may be exported as:

* Markdown,
* JSON,
* PDF later,
* signed archive later,
* audit bundle later.

MVP should support simple structured evidence first.

---

## Evidence Redaction

Evidence may contain sensitive data.

Before export or display, Aegis may need to:

* redact personal data,
* remove credentials,
* mask sensitive fields,
* omit restricted context,
* summarize tool results,
* classify evidence sensitivity.

Redactions should be recorded when relevant.

---

## Evidence Completeness

Evidence completeness should be measurable.

Possible completeness checks:

* run identity present,
* input reference present,
* model call reference present,
* tool decisions present,
* policy decisions present,
* approval records present when applicable,
* output reference present,
* eval result present if required,
* outcome record present if claimed.

---

## MVP-A Evidence Scope

MVP-A should generate an Evidence Pack containing:

1. run identity,
2. request summary,
3. run timeline,
4. model/mock model call,
5. tool proposal,
6. policy decision,
7. tool allow/deny/approval status,
8. final output,
9. evidence generation timestamp,
10. incomplete-evidence notes if needed.

---

## MVP-B Evidence Scope

MVP-B should add:

1. memory references,
2. memory admission decisions,
3. feedback records,
4. eval result details,
5. business outcome record,
6. richer evidence completeness scoring.

---

## Evidence Events

Examples:

* `evidence.generation_requested`,
* `evidence.generated`,
* `evidence.incomplete`,
* `evidence.redacted`,
* `evidence.exported`,
* `evidence.export_failed`.

---

## Evidence Fitness Checks

The Evidence and Audit Plane is healthy when:

1. every completed governed run has evidence,
2. incomplete evidence is recorded,
3. evidence links to run events,
4. evidence links to policy decisions,
5. evidence links to tool decisions,
6. evidence links to evals when available,
7. evidence links to outcomes when claimed,
8. sensitive evidence can be redacted.

---

## North Star

The Evidence and Audit Plane exists so Aegis can prove what happened.

No evidence, no trust.
