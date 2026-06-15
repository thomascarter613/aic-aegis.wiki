Runtime policy decisions, safety checks, redaction, and fail-closed rules for **AIC Aegis**.

---

## Purpose

The **Policy and Safety Plane** enforces runtime rules for governed AI work.

Policy should not live only in documents, prompts, or human memory.

Aegis must make policy executable, testable, recordable, and enforceable during AI execution.

---

## Core Rule

Aegis Law:

> **No sensitive action without policy.**

Sensitive actions require runtime policy checks.

---

## Why Policy and Safety Matter

AI workflows may:

* use sensitive context,
* retrieve governed memory,
* call tools,
* create outputs,
* send messages,
* update systems,
* admit memory,
* export evidence,
* influence business decisions.

Each sensitive step may require policy.

---

## Policy Plane Responsibilities

The Policy and Safety Plane owns:

* policy checkpoints,
* policy decisions,
* policy reasons,
* policy versions,
* data classification,
* redaction,
* sanitization,
* escalation,
* fail-closed behavior,
* safety boundaries,
* policy decision records.

---

## Policy Decisions

Initial policy decision values:

| Decision           | Meaning                                          |
| ------------------ | ------------------------------------------------ |
| `allow`            | Action may proceed                               |
| `deny`             | Action may not proceed                           |
| `require_approval` | Human or authorized approval required            |
| `sanitize`         | Input/output/tool result must be sanitized       |
| `redact`           | Sensitive information must be removed            |
| `escalate`         | Higher authority or review required              |
| `defer`            | Action should wait until more information exists |

---

## Policy Checkpoints

Policy checkpoints should exist at sensitive boundaries.

Examples:

* gateway entry,
* context retrieval,
* memory retrieval,
* prompt assembly,
* model call,
* tool proposal,
* tool execution,
* memory admission,
* output release,
* evidence export,
* business system mutation.

---

## Policy Enforcement Points

Policy Enforcement Points ask for and enforce policy decisions.

Examples:

* API Gateway,
* Runtime,
* Memory Plane,
* Tool Broker,
* Evidence Exporter,
* Output Release Handler.

---

## Policy Decision Point

The Policy Decision Point evaluates policy and returns a decision.

Initial options:

* mock policy adapter for local tests,
* OPA/Rego adapter,
* future adapter-neutral policy engines.

The domain should know about policy decisions, not policy engine internals.

---

## Policy Decision Record

Every policy decision should record:

| Field                | Purpose                             |
| -------------------- | ----------------------------------- |
| `policy_decision_id` | Unique decision identifier          |
| `tenant_id`          | Tenant scope                        |
| `run_id`             | Run reference when applicable       |
| `trace_id`           | Trace reference                     |
| `actor`              | User, agent, system, or service     |
| `checkpoint`         | Where decision occurred             |
| `decision`           | allow, deny, require approval, etc. |
| `reason`             | Human-readable reason               |
| `policy_id`          | Policy identifier                   |
| `policy_version`     | Policy version                      |
| `input_hash`         | Input hash when useful              |
| `created_at`         | Timestamp                           |

---

## Fail-Closed Rules

High-risk actions should fail closed.

Fail-closed means:

> If Aegis cannot determine that a high-risk action is safe, the action should not proceed.

Example:

* If policy is unavailable, `email.send` should not execute.
* If tenant scope cannot be verified, memory retrieval should be denied.
* If tool risk is unknown, execution should be blocked.
* If output contains restricted data, release should be blocked or redacted.

---

## Data Classification

Initial data classifications:

| Classification | Meaning                        |
| -------------- | ------------------------------ |
| `public`       | Safe for broad use             |
| `internal`     | Internal business information  |
| `confidential` | Sensitive business information |
| `sensitive`    | Requires special handling      |
| `restricted`   | Highest protection level       |

Classification should influence:

* retrieval,
* prompt assembly,
* tool use,
* evidence export,
* redaction,
* retention.

---

## Redaction

Redaction removes sensitive data from:

* model inputs,
* model outputs,
* tool results,
* evidence exports,
* logs,
* telemetry,
* run timelines.

Redaction should be recorded when relevant.

---

## Sanitization

Sanitization modifies data to reduce risk without necessarily removing all content.

Examples:

* removing credentials,
* normalizing unsafe input,
* stripping scripts,
* masking identifiers,
* reducing excessive context,
* replacing sensitive values with placeholders.

---

## Safety Boundaries

Aegis should define boundaries around:

* high-risk tools,
* sensitive data,
* tenant isolation,
* memory admission,
* external messages,
* business mutations,
* evidence export,
* autonomy levels.

---

## MVP-A Policy Scope

MVP-A should include:

1. policy decision interface,
2. policy decision record,
3. mock or simple policy adapter,
4. tool policy checkpoint,
5. high-risk action denial or approval gate,
6. fail-closed behavior for high-risk tools,
7. policy events,
8. policy references in Evidence Pack.

---

## Policy Events

Examples:

* `policy.decision_requested`,
* `policy.decided`,
* `policy.unavailable`,
* `policy.fail_closed`,
* `policy.redaction_required`,
* `policy.approval_required`.

---

## Policy Fitness Checks

The Policy and Safety Plane is healthy when:

1. sensitive actions require policy,
2. policy decisions are recorded,
3. policy decisions include reasons,
4. high-risk actions fail closed,
5. policy engine details do not leak into domain core,
6. redactions are recorded,
7. approval decisions are linked to policy,
8. Evidence Packs include policy references.

---

## North Star

The Policy and Safety Plane exists to make safety executable, not aspirational.
