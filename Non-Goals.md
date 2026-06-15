What Aegis should not become.

---

## Purpose

This page defines what Aegis should intentionally avoid.

Non-goals protect the project from scope creep, architectural drift, and premature complexity.

Aegis should become an AI Reliability Control Plane.

It should not become every possible AI platform feature at once.

---

## Core Non-Goal

The core non-goal is:

> Aegis should not become the AI agent itself.

Aegis should become the layer that governs agents, model calls, memory, tools, policies, evidence, evals, feedback, and outcomes.

---

## Product Non-Goals

Aegis is not:

- a generic chatbot framework,
- a prompt collection,
- a basic RAG app,
- a vector database wrapper,
- an unmanaged agent framework,
- a multi-agent swarm platform,
- a model provider,
- a fine-tuning platform,
- a generic workflow builder,
- or a no-code automation product in the MVP.

Aegis may integrate with these kinds of systems later, but they are not the core product.

---

## MVP Non-Goals

The MVP should not include:

- enterprise SSO,
- billing,
- marketplace,
- full SaaS administration,
- production-grade multi-tenancy,
- complex admin dashboard,
- visual workflow builder,
- full connector ecosystem,
- autonomous browser operation,
- model fine-tuning,
- production HIPAA or PCI support,
- regulated-grade compliance claims,
- high-scale cloud infrastructure,
- or generalized agent orchestration.

The MVP should prove the control loop first.

---

## Architecture Non-Goals

Aegis should not:

- split every plane into a separate microservice too early,
- let provider SDKs leak into the domain core,
- make infrastructure the center of the architecture,
- tie the domain model to OPA internals,
- tie the domain model to Postgres row types,
- tie the domain model to OpenTelemetry SDK types,
- require cloud deployment to run locally,
- or make the UI the source of truth.

Aegis should begin as a modular local-first system with clean logical boundaries.

---

## Memory Non-Goals

Aegis should not treat memory as:

- an ungoverned vector dump,
- model-owned state,
- automatically trusted content,
- permanent by default,
- tenant-agnostic,
- source-free,
- correction-free,
- or impossible to expire.

The model may propose memory.

The Memory Admission Gate decides whether memory becomes durable.

---

## Tool Non-Goals

Aegis should not allow:

- direct model-to-tool execution,
- unmanifested tools,
- unclassified tool risk,
- high-risk actions without approval or denial,
- hidden tool calls,
- unrecorded tool results,
- or tool execution without policy checks.

Tools are where AI becomes useful and dangerous.

Tool use must be brokered.

---

## Policy Non-Goals

Aegis should not rely only on:

- policy documents,
- prompt instructions,
- informal conventions,
- or human memory.

Policy must execute at runtime.

Policy decisions must be recorded.

High-risk actions should fail closed.

---

## Evidence Non-Goals

Aegis should not treat evidence as optional.

Aegis should not rely on raw logs alone.

Aegis should not produce black-box automation without evidence.

A governed run must produce evidence or record why evidence is incomplete.

---

## Evaluation Non-Goals

Aegis should not promote changes based only on vibes.

Aegis should not treat evals as optional decoration.

Aegis should not change prompts, workflows, tools, policies, or memory rules without relevant tests or eval gates as the system matures.

---

## Business Outcome Non-Goals

Aegis should not claim business value without an outcome record.

Aegis should not confuse:

- activity with value,
- output with outcome,
- automation with improvement,
- or estimates with verified results.

Outcomes may be estimated or verified, but they must be labeled accurately.

---

## Autonomy Non-Goals

Aegis should not begin with unmanaged autonomy.

Aegis should not allow AI to perform high-risk, irreversible, external, legal, financial, or customer-impacting actions without controls.

Autonomy must be earned through:

- evidence,
- evals,
- policy,
- approvals,
- feedback,
- and outcomes.

---

## Scope Guardrail

If a proposed feature does not improve at least one of the following, it should probably be deferred:

- identity,
- authorization,
- memory governance,
- tool governance,
- policy enforcement,
- approval handling,
- evidence generation,
- evaluation,
- feedback,
- outcome measurement,
- control coverage,
- reliability,
- auditability.

---

## Final Reminder

Aegis does not merely run AI agents.

Aegis governs AI work.

Anything that weakens that mission should be considered out of scope.
