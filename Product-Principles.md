Product-level rules and operating principles for **AIC Aegis**.

---

## Purpose

Product principles help Aegis make consistent decisions.

They should guide:

- product scope,
- architecture,
- work packets,
- implementation,
- AI agent contributions,
- testing,
- documentation,
- and roadmap decisions.

---

## Principle 1: The Model Proposes; the Platform Disposes

The model may summarize, classify, recommend, draft, reason, and propose.

The platform decides, authorizes, denies, escalates, executes, records, evaluates, and proves.

The model should not directly control:

- credentials,
- durable memory writes,
- irreversible tool execution,
- high-risk actions,
- policy decisions,
- approval decisions,
- or business outcome claims.

---

## Principle 2: Aegis Governs AI Work

Aegis is not just an agent runner.

Aegis governs AI work across:

- identity,
- memory,
- context,
- tools,
- policy,
- approvals,
- evals,
- evidence,
- feedback,
- and outcomes.

If a feature does not improve governed AI work, it should be questioned.

---

## Principle 3: Memory Is Governed State

Memory is not a vector dump.

Memory must have:

- source,
- owner,
- tenant scope,
- subject,
- sensitivity,
- confidence,
- lifecycle status,
- provenance,
- correction path,
- supersession path,
- and expiration rules.

The model may propose memory.

Only the Memory Admission Gate admits durable memory.

---

## Principle 4: Tool Use Must Be Brokered

Tools are where AI becomes useful and dangerous.

Agents and models must not execute tools directly.

Tool use must pass through the Tool Broker, which handles:

- manifest validation,
- schema validation,
- risk classification,
- policy checks,
- approval requirements,
- execution boundaries,
- result filtering,
- event recording,
- and evidence references.

---

## Principle 5: Policy Must Execute at Runtime

Policy in a document is not enough.

Policy in a prompt is not enough.

Aegis must enforce policy during AI execution.

Policy checkpoints should exist before or during:

- context retrieval,
- prompt assembly,
- model calls,
- tool calls,
- memory writes,
- output release,
- evidence export,
- and business system mutation.

---

## Principle 6: Evidence Is a First-Class Product Feature

Evidence is not an afterthought.

Aegis should produce Evidence Packs that explain what happened in a governed run.

Evidence should be useful to:

- founders,
- operators,
- developers,
- reviewers,
- auditors,
- consultants,
- and customers.

A governed run must produce evidence or record why evidence is incomplete.

---

## Principle 7: Evals Are Part of Delivery

Evals are not optional decoration.

Prompts, workflows, policies, tools, memory rules, and agent versions should be evaluated like software.

Aegis should make it possible to say:

> This workflow version is better, safer, cheaper, or more reliable than the previous version.

---

## Principle 8: Business Outcomes Are the Final Score

The platform is not successful merely because the AI responded.

It is successful when AI work improves measurable outcomes.

Examples:

- time saved,
- faster response,
- fewer errors,
- better follow-up,
- reduced rework,
- risk prevented,
- improved compliance posture,
- higher revenue throughput.

Aegis should not claim business value without an outcome record.

---

## Principle 9: Fail Closed for High-Risk Actions

If Aegis cannot determine whether a high-risk action is safe, the action should not proceed.

High-risk actions should be denied or approval-gated by default.

Example:

> If policy is unavailable, `email.send` should not execute.

---

## Principle 10: Start Local-First and Modular

The MVP should start local-first.

Aegis should begin as a modular system with clear logical boundaries.

Do not split every plane into a physical microservice before the core product loop is proven.

---

## Principle 11: Stay Headless and API-First

Aegis should not depend on one UI.

The core product should be accessible through APIs and clean application boundaries.

UIs, SDKs, CLIs, and integrations should sit on top of the core.

---

## Principle 12: Keep the Domain Core Clean

The domain core should not depend on:

- model provider SDKs,
- database clients,
- OPA/Rego internals,
- Redis clients,
- OpenTelemetry SDKs,
- MCP SDK types,
- UI framework types,
- cloud SDKs.

Infrastructure should depend inward.

---

## Principle 13: Autonomy Must Be Earned

Aegis should not begin with unmanaged autonomy.

Autonomy should increase only when supported by:

- evidence,
- policy,
- evals,
- approvals,
- feedback,
- and outcomes.

---

## Principle 14: Prefer Proof Over Claims

Aegis should prefer:

- evidence over assertion,
- evals over vibes,
- outcome records over ROI claims,
- decision records over memory,
- schemas over ambiguity,
- and work packets over random implementation.

---

## Principle 15: Preserve the Aegis Laws

Product and implementation decisions must preserve the Aegis Laws.

If a feature violates the laws, it should be rejected, redesigned, or explicitly escalated for decision review.

---

## Product Decision Test

Before adding a feature, ask:

1. Does this improve governed AI work?
2. Does it preserve the model/platform boundary?
3. Does it improve memory, tools, policy, evidence, evals, feedback, or outcomes?
4. Can it be explained through the Aegis Laws?
5. Does it belong in the MVP, or should it wait?
6. Can it be tested?
7. Can it produce evidence?
8. Does it avoid unnecessary complexity?

---

## North Star

Aegis exists to make AI work safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

Every principle should support that goal.
