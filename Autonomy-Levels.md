Observe-only, draft-only, approval-gated, bounded autonomous, and future trust levels.

---

## Purpose

Autonomy Levels define how much freedom an AI workflow has to act.

Aegis should not treat autonomy as all-or-nothing.

Autonomy should increase only when evidence, evals, policy, approvals, feedback, and outcomes justify it.

Aegis Law:

> **No unmanaged autonomy.**

---

## Core Principle

AI autonomy must be earned through proof.

A workflow should not become more autonomous simply because the model seems capable.

It should become more autonomous only when Aegis can prove reliability.

---

## Autonomy Level Overview

| Level | Name                  | Meaning                                                         |
| ----- | --------------------- | --------------------------------------------------------------- |
| 0     | Observe Only          | AI output is logged or evaluated but does not act               |
| 1     | Draft Only            | AI can draft or suggest, but not execute                        |
| 2     | Approval-Gated        | AI can propose actions that require approval                    |
| 3     | Bounded Autonomous    | AI can execute low-risk actions within strict limits            |
| 4     | Supervised Autonomous | AI can act more broadly with monitoring and rollback            |
| 5     | High-Trust Autonomous | AI has broader authority backed by strong controls and evidence |

---

## Level 0 — Observe Only

AI can analyze or produce output, but no action is taken.

Use when:

* workflow is experimental,
* eval coverage is weak,
* risk is unknown,
* policy is not mature,
* evidence is incomplete.

Example:

* summarize conversation but do not draft or call tools.

---

## Level 1 — Draft Only

AI can create drafts, suggestions, or recommendations.

It cannot execute external actions.

Example:

* draft follow-up email,
* suggest CRM note,
* produce recommended next steps.

This is a good early MVP level.

---

## Level 2 — Approval-Gated

AI can propose actions, but execution requires approval.

Example:

* propose `email.send`,
* create approval request,
* wait for human decision.

This level is appropriate for high-risk or externally visible actions.

---

## Level 3 — Bounded Autonomous

AI can execute low-risk actions within strict constraints.

Examples:

* create internal draft,
* tag a synthetic demo record,
* update non-critical internal metadata,
* create a task suggestion.

Requirements:

* clear policy,
* tool manifest,
* evidence,
* eval coverage,
* rollback or correction path where needed.

---

## Level 4 — Supervised Autonomous

AI can act more broadly but remains monitored.

Requirements:

* strong eval history,
* policy coverage,
* approval exceptions,
* anomaly detection,
* evidence completeness,
* operational monitoring,
* rollback plan.

This is not an MVP target.

---

## Level 5 — High-Trust Autonomous

AI has broad authority in a defined domain.

This requires:

* mature governance,
* strong policy,
* audit-grade evidence,
* high eval confidence,
* verified outcomes,
* operational safeguards,
* incident response,
* human override,
* strong tenant isolation.

This is a long-term possibility, not an early product assumption.

---

## Autonomy Requirements by Level

| Requirement  | L0          | L1          | L2          | L3              | L4              | L5              |
| ------------ | ----------- | ----------- | ----------- | --------------- | --------------- | --------------- |
| Run identity | Required    | Required    | Required    | Required        | Required        | Required        |
| Run events   | Required    | Required    | Required    | Required        | Required        | Required        |
| Evidence     | Basic       | Basic       | Operational | Governance      | Audit-grade     | Regulated-grade |
| Policy       | Basic       | Basic       | Required    | Strong          | Strong          | Strong          |
| Approval     | N/A         | Optional    | Required    | Exception-based | Exception-based | Exception-based |
| Evals        | Recommended | Required    | Required    | Strong          | Strong          | Very strong     |
| Outcomes     | Optional    | Recommended | Required    | Required        | Required        | Required        |

---

## MVP Autonomy Target

MVP should focus on:

* Level 1: Draft Only,
* Level 2: Approval-Gated.

The Golden Workflow should show:

* safe draft creation,
* risky send action blocked or approval-gated.

---

## Autonomy Promotion Rules

Before increasing autonomy, ask:

1. Is evidence complete?
2. Do evals pass?
3. Is policy coverage sufficient?
4. Are tool risks understood?
5. Are approval paths defined?
6. Are outcomes positive?
7. Are failures visible?
8. Is rollback or correction possible?
9. Is tenant isolation protected?
10. Is the change recorded?

---

## Autonomy Regression

A workflow should move down in autonomy if:

* evals fail,
* policy coverage weakens,
* evidence is incomplete,
* unsafe behavior occurs,
* outcomes are disputed,
* feedback is negative,
* tool risk changes,
* memory quality is low.

---

## North Star

Autonomy is not the goal by itself.

Trustworthy autonomy is the goal.

Aegis should increase autonomy only when proof justifies it.
