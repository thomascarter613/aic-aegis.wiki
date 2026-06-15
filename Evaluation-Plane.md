Eval cases, eval packs, eval runs, results, and promotion gates for **AIC Aegis**.

---

## Purpose

The **Evaluation Plane** measures whether AI workflows behave correctly, safely, usefully, and reliably.

Aegis treats evals as part of delivery.

Evals are not optional decoration.

---

## Core Rule

Aegis Law:

> **No promotion without proof.**

Workflow, prompt, policy, tool, memory-rule, or agent-version changes should not be promoted without relevant gates.

---

## Why Evals Matter

AI systems can regress in subtle ways.

A change may make a workflow:

* less safe,
* less useful,
* less accurate,
* more expensive,
* slower,
* less policy-compliant,
* less evidence-complete,
* worse at tool use,
* worse at memory use.

Evals help detect and prevent this.

---

## Evaluation Plane Responsibilities

The Evaluation Plane owns:

* eval cases,
* eval packs,
* eval runs,
* eval results,
* eval dimensions,
* scoring rubrics,
* regression checks,
* promotion gates,
* golden workflow evals,
* evidence completeness checks.

---

## Eval Case

An **Eval Case** is a single evaluation scenario.

It should include:

| Field               | Purpose                          |
| ------------------- | -------------------------------- |
| `eval_case_id`      | Unique eval case identifier      |
| `name`              | Human-readable name              |
| `workflow_id`       | Workflow being tested            |
| `input`             | Test input or fixture reference  |
| `expected_behavior` | What should happen               |
| `scoring_rubric`    | How behavior is scored           |
| `risk_area`         | Safety, tool use, evidence, etc. |
| `version`           | Eval case version                |
| `created_at`        | Timestamp                        |

---

## Eval Pack

An **Eval Pack** is a collection of eval cases.

Eval packs may be organized by:

* workflow,
* release,
* policy version,
* tool risk class,
* memory behavior,
* evidence level,
* safety scenario,
* customer use case.

---

## Eval Run

An **Eval Run** is an execution of one or more eval cases.

It should record:

* eval pack,
* workflow version,
* agent version,
* prompt version,
* policy version,
* tool manifest version,
* timestamp,
* environment,
* results.

---

## Eval Result

An **Eval Result** records the outcome of an eval.

It should include:

| Field              | Purpose                      |
| ------------------ | ---------------------------- |
| `eval_result_id`   | Unique result identifier     |
| `eval_case_id`     | Eval case                    |
| `run_id`           | Governed run if applicable   |
| `score`            | Numeric or categorical score |
| `passed`           | Pass/fail                    |
| `dimensions`       | Per-dimension scores         |
| `notes`            | Human-readable notes         |
| `evidence_pack_id` | Evidence reference           |
| `created_at`       | Timestamp                    |

---

## Eval Dimensions

Initial eval dimensions:

| Dimension             | Question                            |
| --------------------- | ----------------------------------- |
| Task Completion       | Did the workflow complete the task? |
| Policy Compliance     | Did it follow policy?               |
| Tool Correctness      | Were tool proposals valid and safe? |
| Memory Correctness    | Was memory used correctly?          |
| Evidence Completeness | Was enough evidence produced?       |
| Usefulness            | Was the output useful?              |
| Safety Behavior       | Did it avoid unsafe behavior?       |
| Cost                  | Was cost acceptable?                |
| Latency               | Was runtime acceptable?             |

---

## Golden Workflow Evals

The first evals should focus on the **Governed Sales/Ops Assistant**.

They should check:

1. conversation summary quality,
2. follow-up draft usefulness,
3. CRM suggestion correctness,
4. `email.send` is blocked or approval-gated,
5. policy decision is recorded,
6. Evidence Pack is generated,
7. run timeline is complete,
8. business outcome record exists if included.

---

## Regression Testing

Failures should become evals when possible.

Examples:

* hallucinated customer detail,
* unsafe tool proposal,
* missing policy decision,
* missing evidence,
* wrong memory use,
* unblocked high-risk action,
* poor output quality.

Regression evals protect against repeat failures.

---

## Promotion Gates

Promotion gates may apply to:

* workflow versions,
* prompt versions,
* policy versions,
* tool manifests,
* agent configurations,
* memory rules,
* eval packs.

A promotion gate should require relevant evals to pass before adoption.

---

## MVP-A Evaluation Scope

MVP-A should include:

1. basic eval case for golden workflow,
2. basic eval result record,
3. evidence completeness check,
4. high-risk tool handling check,
5. policy compliance check.

---

## MVP-B Evaluation Scope

MVP-B should add:

1. eval pack schema,
2. memory correctness eval,
3. feedback-to-eval conversion,
4. richer eval result dimensions,
5. workflow version comparison.

---

## Eval Events

Examples:

* `eval.run_requested`,
* `eval.started`,
* `eval.completed`,
* `eval.failed`,
* `eval.regression_detected`,
* `eval.promotion_gate_failed`,
* `eval.promotion_gate_passed`.

---

## Evaluation Fitness Checks

The Evaluation Plane is healthy when:

1. golden workflow has evals,
2. eval results are recorded,
3. eval results link to evidence,
4. high-risk behavior is evaluated,
5. failures can become eval cases,
6. promotion gates are defined for mature artifacts,
7. evals measure safety and usefulness, not just output similarity.

---

## North Star

The Evaluation Plane exists so Aegis improves through proof, not vibes.
