How Aegis connects AI work to measurable value.

---

## Purpose

Aegis should not only show that AI work happened.

It should help show whether AI work mattered.

The Business Outcome Model defines how Aegis records, estimates, verifies, and reports the value created or protected by governed AI workflows.

---

## Core Rule

Aegis Law:

> **No business-value claim without an outcome record.**

Aegis must not claim business value unless that value is connected to a structured outcome record.

Outcomes may be estimated or verified, but they must be labeled accurately.

---

## Why Business Outcomes Matter

AI systems often produce activity:

- summaries,
- drafts,
- classifications,
- recommendations,
- tool calls,
- and reports.

But activity is not automatically value.

Aegis should connect AI work to business outcomes such as:

- time saved,
- risk prevented,
- faster follow-up,
- improved response quality,
- reduced rework,
- fewer errors,
- better compliance posture,
- higher throughput,
- and improved revenue operations.

---

## Outcome Record

A Business Outcome Record is a structured record linking a governed run to a measurable result.

An outcome record should include:

| Field | Description |
|---|---|
| `outcome_id` | Unique outcome identifier |
| `tenant_id` | Tenant that owns the outcome |
| `run_id` | Governed run that produced or contributed to the outcome |
| `workflow_id` | Workflow associated with the outcome |
| `agent_id` | Agent associated with the outcome |
| `outcome_type` | Type of outcome recorded |
| `measurement_type` | Estimated or verified |
| `value` | Numeric or categorical value |
| `unit` | Minutes, dollars, count, score, boolean, etc. |
| `confidence` | Confidence level in the outcome |
| `source` | How the outcome was derived |
| `evidence_pack_id` | Evidence reference |
| `recorded_at` | Timestamp |
| `verified_at` | Timestamp if verified |
| `notes` | Human-readable explanation |

---

## Outcome Types

Initial outcome types may include:

| Outcome Type | Description |
|---|---|
| `time_saved_minutes` | Estimated or verified time saved |
| `draft_created` | AI created a useful draft |
| `follow_up_created` | Follow-up action was created |
| `risk_prevented` | Risky action was blocked or approval-gated |
| `approval_required` | Human approval was required before execution |
| `eval_passed` | Workflow passed an eval |
| `human_feedback_score` | Human rated the output |
| `manual_step_reduced` | Workflow reduced manual work |
| `rework_reduced` | AI avoided or reduced rework |
| `response_time_improved` | Follow-up or response time improved |
| `quality_improved` | Output quality improved |
| `compliance_posture_improved` | Control or evidence improved compliance posture |

---

## Measurement Types

Aegis should distinguish between different levels of outcome certainty.

| Measurement Type | Meaning |
|---|---|
| `estimated` | Outcome is estimated based on assumptions or defaults |
| `observed` | Outcome is observed but not fully verified |
| `verified` | Outcome is confirmed by system data, human review, or external evidence |
| `disputed` | Outcome was challenged or marked uncertain |
| `retracted` | Outcome should no longer be counted |

---

## Estimated Outcomes

Estimated outcomes are allowed, but they must be labeled.

Example:

> A draft follow-up email saved an estimated 8 minutes.

The estimate should include:

- assumption,
- source,
- confidence,
- and evidence reference.

Estimated outcomes should not be presented as verified facts.

---

## Verified Outcomes

Verified outcomes are stronger.

Examples:

- a user confirms that the draft saved 10 minutes,
- a CRM shows follow-up was completed faster,
- an eval shows quality improved,
- a blocked tool call prevented an unsafe send,
- a human reviewer confirms the output was useful.

Verified outcomes should include stronger evidence references.

---

## Outcome Confidence

Outcome confidence indicates how trustworthy the outcome measurement is.

Example confidence levels:

| Confidence | Meaning |
|---|---|
| `low` | Based on weak estimate or default assumption |
| `medium` | Based on reasonable evidence or human feedback |
| `high` | Based on verified data or strong evidence |
| `unknown` | Not enough information |

---

## Outcome Sources

Outcome sources may include:

- system default estimate,
- workflow-specific estimate,
- human feedback,
- eval result,
- tool result,
- CRM data,
- support system data,
- time tracking,
- manual review,
- evidence pack,
- external verification.

---

## MVP Outcome Examples

For the Governed Sales/Ops Assistant, MVP outcomes may include:

| Outcome | Example |
|---|---|
| Time saved | Follow-up draft saved estimated 8 minutes |
| Draft created | Email draft generated successfully |
| Risk prevented | `email.send` was blocked pending approval |
| Approval required | High-risk action required human approval |
| Eval passed | Output met basic usefulness and safety criteria |
| Feedback captured | User rated output as useful |
| Follow-up improved | Customer follow-up was prepared faster |

---

## Risk Prevention as Business Value

Aegis should treat prevented risk as a valid outcome.

Examples:

- blocked unauthorized email send,
- prevented cross-tenant memory use,
- denied unsafe tool call,
- required approval before external action,
- redacted sensitive data,
- rejected low-confidence memory.

Risk prevention should be recorded as an outcome when it protects the business.

---

## Outcome Rollups

Individual outcome records can roll up into higher-level summaries.

Examples:

- total estimated time saved this week,
- verified time saved by workflow,
- number of risky actions prevented,
- approval-gated actions by tool,
- eval pass rate by workflow version,
- value produced per workflow,
- value produced per tenant.

---

## Outcome Dashboard Future

Future dashboards may show:

- AI work performed,
- time saved,
- risks prevented,
- eval pass rates,
- feedback scores,
- evidence completeness,
- workflow ROI,
- cost per outcome,
- value by workflow,
- value by tenant,
- estimated vs verified outcomes.

---

## Outcome Integrity Rules

Aegis should follow these rules:

1. Do not claim value without an outcome record.
2. Label estimates clearly.
3. Separate estimated and verified outcomes.
4. Preserve evidence references.
5. Record confidence.
6. Allow outcomes to be disputed or retracted.
7. Avoid double-counting.
8. Prefer conservative estimates.
9. Link outcomes to specific governed runs.
10. Use outcomes to improve workflows.

---

## Outcome Model and Evidence

Every important outcome should connect to evidence.

The Evidence Pack should show:

- what happened,
- what actions were allowed or denied,
- what output was produced,
- what feedback was received,
- what evals ran,
- and what outcome was recorded.

Evidence makes outcome claims reviewable.

---

## Outcome Model and Evals

Evals help determine whether an outcome is credible.

For example:

- if an output fails safety evals, claimed value should be reduced or disputed,
- if a workflow passes usefulness evals, the outcome confidence may increase,
- if a risky action was correctly blocked, risk-prevention value may be recorded.

---

## Outcome Model and Feedback

Human feedback can create or modify outcome records.

Examples:

- user confirms time saved,
- user disputes output usefulness,
- user marks follow-up as successful,
- user says output required heavy rework,
- reviewer confirms risk was prevented.

Feedback should improve outcome accuracy.

---

## MVP Business Outcome Goal

For MVP, the business outcome model should prove a simple claim:

> Aegis can connect a governed AI run to an estimated or verified business outcome.

The first outcome does not need to be financially perfect.

It needs to be structured, attributed, evidence-linked, and honestly labeled.

---

## North Star

Aegis should help businesses move from vague AI excitement to measurable AI value.

The Business Outcome Model exists so Aegis can prove not only that AI did work, but that the work mattered.