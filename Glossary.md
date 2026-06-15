Canonical glossary for the **AIC Aegis** project.

AIC Aegis is the **AIC AI Reliability Control Plane**: a governed runtime layer for making AI systems safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

This glossary defines the core language used across the wiki, repository, architecture documents, work packets, schemas, policies, ADRs, tests, and implementation plans.

---

## A

### Aegis

The short name and codename for the **AIC AI Reliability Control Plane**.

Aegis is the governed runtime layer that wraps AI workflows with memory governance, tool governance, runtime policy checks, evidence generation, evaluations, feedback loops, and business outcome tracking.

---

### Aegis Law

A constitutional rule of the Aegis system.

Aegis Laws define what the system must preserve as it evolves.

Examples:

- The model proposes; the platform disposes.
- No tool execution without brokered authorization.
- No durable memory without admission.
- No evidence-free governed run.
- No business-value claim without an outcome record.

If a law is violated, the system may still be software, but it is no longer Aegis.

---

### AIC

Applied Innovation Corp.

AIC is the company context for the Aegis project.

---

### AIC Aegis

The short product name for the **AIC AI Reliability Control Plane**.

---

### AIC AI Reliability Control Plane

The full product name for Aegis.

AIC AI Reliability Control Plane is a system for governing AI runs, memory, tools, policies, evaluations, evidence, feedback, and business outcomes.

---

### Agent

A software actor that uses AI capabilities to perform or assist with work.

In Aegis, an agent may reason, summarize, classify, draft, recommend, or propose actions, but it does not directly control durable memory, high-risk tools, policy decisions, approvals, or business outcome claims.

---

### Agent Identity

The identity of the agent or workflow responsible for a governed run.

Agent identity should be included in run envelopes, events, traces, evidence packs, and audit records.

---

### Agent Runtime Plane

The Aegis plane responsible for creating and executing governed AI runs.

It owns:

- run lifecycle,
- run state,
- run events,
- orchestration,
- model calls,
- trace propagation,
- tool proposal routing,
- failure handling,
- and evidence triggering.

---

### AgentOps

A category of tooling focused on operating, observing, debugging, evaluating, or managing AI agents.

Aegis overlaps with AgentOps but is broader because it also includes policy enforcement, memory governance, evidence packs, approvals, and business outcome tracking.

---

### AI Governance

The discipline of ensuring AI systems are safe, accountable, policy-aligned, auditable, and trustworthy.

Aegis implements AI governance at runtime rather than only through static documents or after-the-fact reporting.

---

### AI Reliability Control Plane

A control layer that governs AI work across runtime execution, memory, tools, policy, evidence, evaluation, feedback, and outcomes.

This is the product category Aegis is designed to define and occupy.

---

### AI Run

A single execution of an AI workflow, agent, model call chain, or task.

In Aegis, an AI run should become a **governed run** when it is wrapped with identity, policy checks, events, evidence, evaluations, feedback, and outcomes.

---

### Allow

A policy decision meaning the requested action may proceed.

Examples:

- allow a read-only CRM lookup,
- allow creation of an email draft,
- allow use of approved memory,
- allow evidence export after redaction checks.

---

### Application Layer

The Clean Architecture layer that contains use cases, commands, queries, application services, and ports.

The application layer coordinates domain behavior without depending directly on infrastructure details.

---

### Approval

A human or authorized system decision that permits a pending action to proceed.

Approvals are required for certain risky, sensitive, irreversible, or externally visible actions.

---

### Approval Flow

The process by which a risky or sensitive action is paused, reviewed, approved, denied, or escalated.

Example:

1. model proposes `email.send`,
2. Tool Broker classifies it as high risk,
3. policy returns `require_approval`,
4. approval request is created,
5. human approves or denies,
6. decision is recorded,
7. evidence is updated.

---

### Approval Gate

A control point that prevents an action from executing until approval is granted.

Approval gates are especially important for high-risk tool calls.

---

### Approval Request

A record indicating that an action requires approval before it may proceed.

An approval request should include:

- request ID,
- tenant ID,
- run ID,
- actor,
- proposed action,
- risk class,
- policy decision,
- reason,
- requested timestamp,
- approver,
- approval status,
- and evidence reference.

---

### Architecture Decision Record

A written record of an important architecture decision.

Usually abbreviated as **ADR**.

ADRs should explain:

- context,
- decision,
- status,
- consequences,
- alternatives considered,
- and related documents.

---

### Architecture Doctrine

The core architectural philosophy of Aegis.

Aegis is designed as a:

> Clean Architecture, domain-driven, event-rich, selectively CQRS, policy-enforced, evidence-first, headless, API-first, local-first, cloud-native-capable, enterprise-governance-grade AI Reliability Control Plane for provable AI work.

---

### Architecture Fitness Function

A test, rule, check, or review criterion that protects architecture quality.

Examples:

- domain core must not import provider SDKs,
- high-risk tool calls must pass through policy,
- all governed runs must produce evidence,
- memory writes must pass through admission,
- tenant-owned records must be tenant-scoped.

---

### Audit Trail

A connected record of what happened during a governed AI run.

An audit trail may include:

- run events,
- model calls,
- tool proposals,
- tool calls,
- policy decisions,
- approvals,
- memory references,
- evidence packs,
- eval results,
- feedback records,
- and business outcomes.

---

### Auditable

Able to be reviewed, explained, and verified after the fact.

Aegis aims to make AI work auditable through events, evidence packs, policy records, trace identity, and structured outcomes.

---

### Autonomy Level

A declared level of freedom granted to an AI workflow.

Example autonomy levels may include:

| Level | Name | Meaning |
|---|---|---|
| 0 | Observe Only | AI output is logged or evaluated but does not act |
| 1 | Draft Only | AI can draft but not execute |
| 2 | Approval-Gated | AI can propose actions requiring human approval |
| 3 | Bounded Autonomous | AI can execute low-risk actions within strict limits |
| 4 | Supervised Autonomous | AI can act more broadly with monitoring and rollback |
| 5 | High-Trust Autonomous | AI has broader authority backed by strong evidence, evals, controls, and outcomes |

Aegis should increase autonomy only when evidence, evals, policy, approvals, and outcomes justify it.

---

## B

### Bounded Context

A domain-driven design boundary where terms, rules, models, and responsibilities are internally consistent.

Aegis bounded contexts include:

- Runtime Context,
- Memory Context,
- Tool Governance Context,
- Policy Context,
- Evidence Context,
- Evaluation Context,
- Feedback Context,
- Outcome Context,
- Identity/Tenant Context,
- Integration Context.

---

### Brokered Authorization

The requirement that tool execution and sensitive actions pass through a broker or control point before execution.

In Aegis, agents do not directly execute tools.

The Tool Broker validates, classifies, authorizes, blocks, approval-gates, or executes proposed tool calls.

---

### Business Outcome

A measurable result connected to AI work.

Examples:

- time saved,
- risk prevented,
- draft created,
- follow-up completed,
- customer response improved,
- rework reduced,
- approval required,
- eval passed,
- human feedback score improved.

---

### Business Outcome Record

A structured record that connects an AI run to business value.

Outcome records should distinguish between:

- estimated outcomes,
- and verified outcomes.

Aegis should not claim business value without an outcome record.

---

### Business Outcome Tracking

The practice of recording, measuring, and reviewing whether AI work improved business results.

Aegis treats business outcomes as part of reliability, not as optional reporting.

---

## C

### Canonical Source of Truth

The authoritative location where a particular kind of information is defined.

For Aegis:

1. code is the source of truth for implementation,
2. schemas and contracts are the source of truth for data shape,
3. ADRs are the source of truth for architecture decisions,
4. product decision records are the source of truth for product decisions,
5. work packets are the source of truth for scoped execution,
6. architecture docs are the source of truth for design intent,
7. wiki pages are the human-readable navigation layer.

---

### Clean Architecture

An architectural style that keeps the domain core independent from infrastructure, frameworks, UI, databases, and external providers.

The dependency rule is:

> Dependencies point inward.

In Aegis, the domain core should not depend on:

- model provider SDKs,
- database clients,
- Redis clients,
- OPA/Rego internals,
- OpenTelemetry SDKs,
- MCP SDK types,
- UI framework types,
- or cloud SDKs.

---

### Cloud-Native-Capable

Able to evolve into a cloud-native deployment model without requiring cloud complexity in the MVP.

Aegis should begin local-first but preserve a path toward containers, workers, managed storage, queues, observability, and scalable deployment.

---

### Command

An operation that changes system state.

Examples:

- CreateRun,
- StartRun,
- AppendRunEvent,
- ProposeToolCall,
- BrokerToolCall,
- RequestApproval,
- RecordPolicyDecision,
- GenerateEvidencePack,
- RunEvaluation,
- CaptureFeedback,
- RecordBusinessOutcome,
- AdmitMemoryCandidate,
- CompleteRun,
- FailRun.

---

### Command Query Responsibility Segregation

See **CQRS**.

---

### Compliance Posture

The project’s stated position on compliance scope, controls, assumptions, and limitations.

For MVP, Aegis should not claim production-grade compliance for regulated domains unless controls, evidence, policies, and testing support that claim.

---

### Context Governance

The practice of controlling what context is retrieved, included, trusted, redacted, or excluded from an AI run.

Context governance helps prevent unsafe, stale, irrelevant, sensitive, or unauthorized information from influencing model behavior.

---

### Control

A safeguard that prevents, detects, records, or corrects risk.

Examples:

- policy check,
- approval gate,
- tenant isolation,
- evidence generation,
- eval gate,
- memory admission,
- tool broker validation,
- redaction,
- audit log.

---

### Control Catalog

The canonical list of controls Aegis implements or plans to implement.

The control catalog should map risks to controls and controls to evidence.

---

### Control Coverage

The degree to which important risks are addressed by actual controls.

Aegis should improve control coverage over time.

---

### Control Plane

A system layer that governs, coordinates, authorizes, configures, observes, and manages work performed by other systems.

Aegis is a control plane for AI work.

---

### Correctable

Able to be fixed after errors are discovered.

Aegis should make AI work correctable through feedback, memory correction, policy updates, evals, workflow versioning, and evidence review.

---

### CQRS

Command Query Responsibility Segregation.

A pattern that separates operations that change state from operations that read or assemble data.

Aegis uses selective CQRS where it improves clarity between controlled writes and optimized reads.

---

### Critical Tool

A tool whose execution could cause destructive, legal, financial, regulated, irreversible, or high-impact changes.

Critical tools should be denied by default until explicit governance exists.

---

## D

### Data Architecture

The design of how Aegis stores, retrieves, relates, and governs data.

Aegis uses PostgreSQL as the canonical truth layer for MVP and v1, with pgvector supporting semantic retrieval.

---

### Data Classification

The labeling of data according to sensitivity and handling requirements.

Example classes:

- public,
- internal,
- confidential,
- sensitive,
- restricted.

Data classification affects policy, retrieval, redaction, evidence export, and tool authorization.

---

### Decision Log

A chronological record of important product, architecture, technical, and governance decisions.

---

### Defer

A policy decision meaning the action should not proceed now and should be postponed until more information, approval, evidence, or system readiness exists.

---

### Deny

A policy decision meaning the requested action is not allowed.

Denied actions should be recorded as events and included in evidence when relevant.

---

### Domain Core

The innermost Clean Architecture layer containing Aegis domain entities, value objects, domain services, and rules.

The domain core should remain independent of external infrastructure.

---

### Domain Event

A record that something meaningful happened in the domain.

Examples:

- RunCreated,
- ToolProposalReceived,
- PolicyDecisionRecorded,
- EvidencePackGenerated,
- MemoryCandidateRejected,
- BusinessOutcomeRecorded.

---

### Domain-Driven Design

An approach to software design that models the business domain explicitly.

Aegis uses domain-driven design to keep concepts like runs, tools, policies, evidence, memory, evals, feedback, and outcomes clear and enforceable.

---

### Durable Memory

Memory that persists beyond a single run or session.

Durable memory must pass through the Memory Admission Gate before it becomes trusted state.

---

## E

### Edge Adapter

An adapter at the boundary between Aegis and an external system, such as a model provider, policy engine, database, telemetry system, CRM, email system, or storage service.

---

### Enterprise-Governance-Grade

Designed with enterprise-grade governance concepts in mind, even if the MVP begins local-first.

This means Aegis should preserve paths toward auditability, policy enforcement, tenant isolation, evidence, approvals, controls, and compliance support.

---

### Episodic Memory

Memory about events or experiences.

In Aegis, episodic memory may describe what happened during prior runs, interactions, workflows, customer events, or operational moments.

Episodic memory should have provenance, scope, confidence, sensitivity, and lifecycle status.

---

### Error Event

A run event that records a failure, exception, denial, unavailable dependency, invalid proposal, or other abnormal condition.

Aegis should not allow silent failure.

---

### Eval

Short for evaluation.

An eval tests or scores an AI workflow, prompt, policy, tool behavior, memory behavior, output quality, or evidence completeness.

---

### Eval Case

A single evaluation scenario with input, expected behavior, scoring rules, and pass/fail criteria.

---

### Eval Dimension

A category of behavior measured by an eval.

Examples:

- task completion,
- policy compliance,
- tool correctness,
- memory correctness,
- evidence completeness,
- usefulness,
- safety behavior,
- cost,
- latency.

---

### Eval Gate

A promotion control requiring evals to pass before an artifact is promoted.

Artifacts may include:

- workflow versions,
- prompt versions,
- policy versions,
- tool manifest versions,
- agent versions,
- memory rules,
- eval packs.

---

### Eval Pack

A group of eval cases organized around a workflow, risk class, feature, release, or artifact version.

---

### Eval Result

The recorded result of running an eval.

An eval result should include:

- eval ID,
- eval version,
- run ID,
- score,
- pass/fail status,
- dimensions,
- notes,
- timestamp,
- and evidence reference.

---

### Evaluation Plane

The Aegis plane responsible for evaluating AI behavior, protecting promotion, detecting regressions, and recording eval results.

---

### Evidence

Structured proof of what happened during AI work.

Evidence is not merely raw logging.

Evidence should be understandable and useful to humans reviewing safety, quality, compliance, operations, or business value.

---

### Evidence and Audit Plane

The Aegis plane responsible for evidence packs, audit trails, trust artifacts, evidence export, evidence completeness, redaction, and retention.

---

### Evidence Architecture

The design of how evidence is generated, structured, stored, redacted, exported, and linked to runs, policies, tools, evals, memory, feedback, and outcomes.

---

### Evidence Export

A portable version of evidence.

Possible formats include:

- Markdown,
- JSON,
- PDF,
- signed archive,
- audit bundle.

---

### Evidence Level

A maturity level describing the strength of evidence produced by Aegis.

| Level | Name | Description |
|---|---|---|
| 0 | None | No evidence |
| 1 | Basic | Run ID, input reference, output reference, timestamps |
| 2 | Operational | Events, model calls, tool calls, policy decisions |
| 3 | Governance | Approvals, memory refs, evals, redaction, outcomes |
| 4 | Audit-grade | Hashes, signed exports, immutable retention |
| 5 | Regulated-grade | Legal hold, WORM retention, external attestations |

The MVP target is **Evidence Level 2 — Operational Evidence**.

---

### Evidence Pack

A trust artifact that explains what happened during a governed run.

An Evidence Pack should answer:

- Who requested the work?
- What was requested?
- Which workflow ran?
- What memory or context was used?
- What model was called?
- What tools were proposed?
- What policies were checked?
- What was allowed, denied, or approval-gated?
- What output was produced?
- What evals ran?
- What feedback was captured?
- What business outcome was recorded?

---

### Evidence-First

A design principle requiring evidence to be treated as a first-class product feature, not an afterthought.

Aegis should produce evidence as part of normal runtime behavior.

---

### Event

A structured record that something happened.

Aegis is event-rich from day one.

Core event families include:

- `run.*`,
- `model.*`,
- `memory.*`,
- `tool.*`,
- `policy.*`,
- `approval.*`,
- `evidence.*`,
- `eval.*`,
- `feedback.*`,
- `outcome.*`.

---

### Event-Rich

Designed to capture important system activity as events.

Aegis is event-rich so that AI work can be reconstructed, reviewed, evaluated, and proven.

---

### Event Sourcing

A persistence approach where state is reconstructed from a sequence of events.

Aegis may use full event sourcing later if replay and reconstruction requirements justify it.

The MVP can begin with state tables plus a `run_events` table.

---

## F

### Fail-Closed

A safety behavior where the system denies or blocks an action when it cannot determine whether the action is safe.

Example:

> If policy is unavailable, a high-risk action such as `email.send` should not execute.

---

### Feedback

Human or system-provided information about the quality, safety, usefulness, correctness, or outcome of AI work.

Feedback should be structured so it can improve memory, evals, policies, workflows, prompts, and tools.

---

### Feedback Architecture

The design of how feedback is captured, classified, reviewed, converted into improvements, and linked to evidence and outcomes.

---

### Feedback Context

The bounded context responsible for feedback records, corrections, failure classification, and improvement recommendations.

---

### Feedback Loop

The process by which feedback becomes system improvement.

Example:

```text
feedback
  -> classification
  -> recommendation or candidate
  -> human/developer review
  -> artifact change
  -> evals/tests
  -> promotion
````

---

### Feedback Record

A structured record of feedback about an AI run, output, tool decision, memory record, evidence pack, eval, or business outcome.

---

### Fitness Function

See **Architecture Fitness Function**.

---

## G

### Gateway

The external API or boundary through which users, applications, SDKs, CLIs, or integrations interact with Aegis.

The gateway may enforce tenant context, authentication, authorization, request validation, and initial policy checks.

---

### Golden Workflow

The first canonical workflow used to prove the Aegis MVP.

For Aegis, the golden workflow is the **Governed Sales/Ops Assistant**.

---

### Governable

Able to be controlled by explicit policies, boundaries, permissions, checks, and review mechanisms.

Aegis makes AI workflows governable.

---

### Governed Memory

Memory that has been scoped, classified, sourced, admitted, corrected, expired, and made auditable.

---

### Governed Run

A single AI workflow execution wrapped by Aegis controls.

A governed run should include:

* tenant identity,
* agent identity,
* run identity,
* trace identity,
* events,
* policy decisions,
* tool governance,
* memory references,
* evidence,
* evals,
* feedback,
* and outcome records.

---

### Governed Sales/Ops Assistant

The first canonical Aegis workflow.

It analyzes a synthetic customer conversation, summarizes important details, drafts follow-up, proposes CRM updates, routes tool actions through the Tool Broker, generates evidence, runs evals, captures feedback, and records an outcome.

---

### Governance Evidence

Evidence that includes approvals, memory references, evals, redaction decisions, policy decisions, and outcomes.

Governance evidence is stronger than basic operational logs.

---

## H

### Headless

Designed to operate without requiring a specific user interface.

Aegis should be API-first so that UIs, SDKs, CLIs, and integrations can be built on top.

---

### High-Risk Action

An action that can affect customers, business records, external systems, money, legal obligations, reputation, privacy, security, or irreversible state.

High-risk actions should be denied or approval-gated by default.

---

### High-Risk Tool

A tool capable of high-impact or externally visible changes.

Example:

* `email.send`.

---

### Human Approval

A decision made by a human reviewer to allow or deny an action.

Human approval should be recorded as part of the audit trail and evidence pack.

---

### Human-in-the-Loop

A design pattern where human review is required before certain AI-proposed actions may proceed.

Aegis uses human-in-the-loop controls for risky or sensitive work.

---

## I

### Identity

The attribution data required to know who or what performed work.

A governed run should include:

* `tenant_id`,
* `agent_id`,
* `run_id`,
* `trace_id`.

Additional identity may include:

* user ID,
* actor ID,
* workflow ID,
* tool ID,
* policy ID,
* model ID.

---

### Identity/Tenant Context

The bounded context responsible for tenants, users, roles, permissions, agent identities, and tenant isolation.

---

### Infrastructure Adapter

An implementation detail that connects Aegis to an external system.

Examples:

* Postgres repository,
* Redis queue,
* OPA policy adapter,
* OpenTelemetry exporter,
* model provider adapter,
* email adapter,
* CRM adapter.

Infrastructure adapters must depend inward on ports and domain abstractions.

---

### Integration Context

The bounded context responsible for integrations with external systems, model providers, tools, telemetry, storage, and future connector ecosystems.

---

## L

### Learning and Business Outcome Plane

The Aegis plane responsible for feedback, learning loops, business outcome records, improvement recommendations, and measurable value tracking.

---

### Learning Loop

The process by which Aegis turns feedback and outcomes into controlled improvements.

The model does not rewrite itself automatically.

Aegis should require review, artifact changes, evals, and promotion gates.

---

### LLMOps

A category of tooling focused on operating, monitoring, evaluating, and managing large language model applications.

Aegis overlaps with LLMOps but includes stronger runtime governance, tool governance, memory admission, evidence, approvals, and outcome tracking.

---

### Local-First

Designed to run locally for development, testing, demonstration, and MVP validation.

Aegis should begin local-first to reduce complexity and accelerate iteration.

---

### Low-Write Tool

A tool that creates low-risk drafts, suggestions, or non-external changes.

Example:

* `email.create_draft`.

---

## M

### MCP

Model Context Protocol.

Aegis may support MCP as an adapter later, but MCP should not define the Aegis domain core.

---

### Medium-Write Tool

A tool that modifies non-critical business records or state.

Medium-write tools may require policy checks and sometimes approval depending on context.

---

### Memory

Information that can be used by AI systems across or within runs.

In Aegis, memory is governed state, not an untrusted vector dump.

---

### Memory Admission Decision

A decision about whether proposed memory becomes durable memory.

Possible decisions:

* admit,
* reject,
* queue for review,
* mark low confidence,
* require more evidence,
* supersede existing memory,
* expire existing memory.

---

### Memory Admission Gate

The component responsible for deciding whether memory candidates become durable memory.

The model may propose memory.

Only the Memory Admission Gate admits durable memory.

---

### Memory Architecture

The design of how memory is represented, retrieved, admitted, corrected, superseded, expired, and governed.

---

### Memory Candidate

A proposed memory item that has not yet been admitted as durable memory.

Memory candidates may be produced by models, workflows, feedback, or humans.

---

### Memory Context

The bounded context responsible for memory records, memory candidates, retrieval, admission, correction, supersession, expiration, and provenance.

---

### Memory Correction

The process of fixing inaccurate or outdated memory.

Correction should preserve provenance and history where appropriate.

---

### Memory Event

An event related to memory.

Examples:

* `memory.candidate_proposed`,
* `memory.admitted`,
* `memory.rejected`,
* `memory.corrected`,
* `memory.superseded`,
* `memory.expired`,
* `memory.retrieved`.

---

### Memory Governance

The practice of controlling how memory is created, retrieved, trusted, corrected, expired, and audited.

---

### Memory Plane

The Aegis plane responsible for governed memory.

It owns:

* memory records,
* memory candidates,
* retrieval rules,
* admission,
* correction,
* supersession,
* expiration,
* sensitivity,
* confidence,
* provenance,
* and auditability.

---

### Memory Provenance

Information about where memory came from and why it should be trusted.

Memory provenance may include:

* source,
* creator,
* run ID,
* evidence reference,
* timestamp,
* confidence,
* sensitivity,
* and supersession history.

---

### Memory Record

An admitted durable memory item.

A memory record should include:

* memory ID,
* tenant ID,
* subject,
* content,
* source,
* confidence,
* sensitivity,
* lifecycle status,
* provenance,
* created timestamp,
* updated timestamp,
* expiration rules,
* and evidence reference where applicable.

---

### Memory Retrieval

The process of finding and returning memory for a run.

Retrieval should obey tenant scope, data classification, sensitivity, confidence, policy, and relevance rules.

---

### Memory Supersession

The process of replacing outdated memory with newer or more accurate memory while preserving history.

---

### Model Call

A request to an AI model and the corresponding response.

A model call record may include:

* model provider,
* model name,
* prompt or prompt reference,
* input reference,
* output reference,
* timestamp,
* token usage,
* cost,
* latency,
* and trace ID.

---

### Model Provider Adapter

An adapter that connects Aegis to a specific model provider.

The domain core should not depend on model provider SDKs.

---

### Model Proposes; Platform Disposes

The core Aegis rule.

The model may propose actions.

The platform decides whether those actions are allowed, denied, approval-gated, executed, recorded, evaluated, and proven.

---

### Modular Monolith

A single deployable system with strong internal module boundaries.

Aegis should start as a modular local-first system before splitting into microservices.

---

### MVP

Minimum Viable Product.

For Aegis, the MVP should prove the core control loop through a governed Sales/Ops workflow.

---

### MVP-A

The first MVP phase.

MVP-A proves the **Proof Loop**:

1. create run,
2. record events,
3. receive model or mock-model tool proposal,
4. route proposal through Tool Broker,
5. make policy decision,
6. allow safe work,
7. block or approval-gate risky work,
8. generate Evidence Pack,
9. show run timeline.

---

### MVP-B

The second MVP phase.

MVP-B adds the **Learning Loop**:

1. governed memory retrieval,
2. memory candidate proposal,
3. Memory Admission Gate,
4. feedback capture,
5. basic eval result,
6. business outcome record.

---

### MVP Wedge

The focused product slice the MVP must prove.

For Aegis:

> Wrap any AI workflow with durable memory, governed tool use, runtime policy checks, traces, evals, and evidence packs.

---

## N

### No Business-Value Claim Without Outcome Record

An Aegis Law requiring business value claims to be backed by structured outcome records.

Aegis may estimate or verify outcomes, but it must label them accurately.

---

### No Durable Memory Without Admission

An Aegis Law requiring durable memory to pass through the Memory Admission Gate.

---

### No Evidence-Free Governed Run

An Aegis Law requiring governed runs to produce evidence or record why evidence is incomplete.

---

### No Silent Failure

An Aegis Law requiring failures to be recorded as events.

---

### No Tool Execution Without Brokered Authorization

An Aegis Law requiring agents and models to route tool calls through the Tool Broker.

---

### Non-Goal

Something the project intentionally should not do.

Examples for the MVP:

* not a full enterprise SaaS,
* not a no-code builder,
* not a generalized agent swarm,
* not a complete connector marketplace,
* not production HIPAA or PCI support.

---

## O

### Observable

Able to be inspected while or after work happens.

Aegis improves observability through traces, run events, logs, metrics, evidence packs, and timelines.

---

### Operational Evidence

Evidence Level 2.

Operational evidence includes:

* run identity,
* events,
* model calls,
* tool calls,
* policy decisions,
* outputs,
* and timestamps.

This is the MVP evidence target.

---

### Operational Trust

The confidence that an AI system can be safely used inside real business operations.

Operational trust requires more than model quality.

It requires memory governance, tool governance, policy enforcement, evaluations, evidence, feedback, and outcome tracking.

---

### Outcome

See **Business Outcome**.

---

### Outcome Architecture

The design of how Aegis records, estimates, verifies, reviews, and reports business outcomes.

---

### Outcome Context

The bounded context responsible for business outcomes, estimates, verification, dashboards, and value tracking.

---

### Outcome Event

An event recording a business result or value claim.

Examples:

* `outcome.recorded`,
* `outcome.verified`,
* `outcome.updated`.

---

### Outcome Measurement

The practice of measuring whether AI work produced value.

Examples:

* time saved,
* risk prevented,
* rework reduced,
* follow-up created,
* eval passed,
* customer response improved.

---

### Outbox Pattern

A pattern for reliably publishing events after database transactions.

Aegis may use outbox events in v1 or later.

---

## P

### pgvector

A PostgreSQL extension for vector search.

Aegis may use pgvector to support semantic retrieval.

Important rule:

> Postgres stores truth. Vectors help find truth.

---

### Plane

A major responsibility area within Aegis.

The seven core planes are:

1. Agent Runtime Plane,
2. Memory Plane,
3. Tool Governance Plane,
4. Policy and Safety Plane,
5. Evaluation Plane,
6. Evidence and Audit Plane,
7. Learning and Business Outcome Plane.

---

### Policy

A rule or set of rules that determines whether actions are allowed, denied, approval-gated, sanitized, redacted, escalated, or deferred.

Policies should execute at runtime.

---

### Policy and Safety Plane

The Aegis plane responsible for runtime policy decisions, safety rules, data classification, approval requirements, redaction, and fail-closed behavior.

---

### Policy-as-Code

The practice of defining policies in executable, testable, versioned form.

Aegis should use policy-as-code so policies are enforced at runtime instead of merely described in documents or prompts.

---

### Policy Checkpoint

A point in the runtime where policy must be evaluated.

Examples:

* gateway,
* memory retrieval,
* prompt assembly,
* model call,
* tool proposal,
* tool execution,
* memory admission,
* output release,
* evidence export.

---

### Policy Context

The bounded context responsible for policy checkpoints, policy decisions, policy versions, reasons, and enforcement behavior.

---

### Policy Decision

A recorded runtime decision made by policy logic.

Possible values include:

* `allow`,
* `deny`,
* `require_approval`,
* `sanitize`,
* `redact`,
* `escalate`,
* `defer`.

---

### Policy Decision Point

The component that evaluates policy and returns a decision.

Example:

* OPA/Rego adapter,
* mock policy adapter,
* future policy engine adapter.

---

### Policy Decision Record

A structured record of a policy decision.

It should include:

* decision,
* reason,
* policy ID,
* policy version,
* input hash when available,
* tenant ID,
* run ID when applicable,
* actor when applicable,
* timestamp.

---

### Policy Enforcement Point

A system location that asks for or enforces a policy decision.

Examples:

* gateway,
* runtime,
* memory service,
* Tool Broker,
* evidence exporter.

---

### Port

An interface that defines how the application or domain interacts with something external.

Examples:

* PolicyDecisionPort,
* ToolExecutionPort,
* MemoryRepositoryPort,
* EvidenceStorePort,
* ModelProviderPort.

---

### Ports and Adapters

An architectural style where the domain and application layers define ports, and infrastructure implements adapters.

This keeps Aegis independent from specific providers and frameworks.

---

### PostgreSQL

The canonical data store for Aegis MVP and v1.

PostgreSQL stores truth.

pgvector may support search, but vectors are not the truth layer.

---

### Product Charter

The canonical product definition document.

It explains what Aegis is, why it exists, who it serves, what problem it solves, what the MVP includes, and what success means.

---

### Product Decision Record

A written record of an important product decision.

Product decision records should preserve why a product direction was chosen.

---

### Prompt Version

A versioned prompt or prompt configuration used by an agent or workflow.

Prompt changes should be evaluated before promotion.

---

### Promotion Gate

A required check before promoting an artifact.

Artifacts may include:

* workflow,
* prompt,
* policy,
* tool manifest,
* agent version,
* eval pack,
* memory rule.

Promotion should require proof.

---

### Proof Loop

The first MVP loop proving that Aegis can govern useful AI work.

MVP-A focuses on the Proof Loop.

---

### Provenance

Information about origin, source, lineage, and trust.

Provenance is important for memory, evidence, tools, outputs, policy decisions, and business outcomes.

---

### Provable AI Work

AI work that can be explained, attributed, reviewed, evaluated, and connected to evidence.

Aegis is designed for provable AI work.

---

## Q

### Query

An operation that reads or assembles data without changing state.

Examples:

* GetRun,
* GetRunTimeline,
* GetEvidencePack,
* ListPendingApprovals,
* ListMemoryCandidates,
* GetEvalResults,
* GetOutcomeSummary,
* GetControlCoverage.

---

## R

### RAG

Retrieval-Augmented Generation.

RAG retrieves context for model use.

Aegis may use RAG, but Aegis is not merely a RAG system.

Aegis governs whether retrieved context should be used, trusted, redacted, corrected, or excluded.

---

### Redact

A policy decision or transformation that removes sensitive information from output, evidence, context, tool results, or exported records.

---

### Regression

A change that makes the system worse, less safe, less reliable, less accurate, less governed, or less useful.

Aegis should convert failures and regressions into eval cases where possible.

---

### Reliability

The ability of AI work to behave predictably, safely, observably, and correctly enough for business use.

In Aegis, reliability includes governance, evidence, policy, evals, feedback, and outcomes.

---

### Require Approval

A policy decision meaning the action must wait for approval before execution.

---

### Risk Class

A classification describing the risk level of a tool or action.

Initial risk classes:

* `read_only`,
* `low_write`,
* `medium_write`,
* `high_write`,
* `critical`.

---

### Risk Register

The canonical list of known risks, severity, likelihood, controls, mitigations, owners, and status.

---

### Run

A single execution of an AI workflow.

See **Governed Run**.

---

### Run Envelope

The structured container for a governed run.

It should connect identity, input, workflow, agent, model, memory, tools, policy, evidence, evals, feedback, and outcomes.

---

### Run Event

An event associated with a run.

Run events make the run timeline auditable and explainable.

---

### Run Lifecycle

The sequence of states a run moves through.

Example states:

* created,
* running,
* waiting_for_approval,
* blocked,
* completed,
* failed,
* cancelled.

---

### Run Timeline

A human-readable sequence of events explaining what happened during a run.

---

### Runtime Context

The bounded context responsible for run lifecycle, state machine, run events, orchestration, and runtime coordination.

---

### Runtime Loop

The canonical Aegis execution loop.

Example:

```text
request
  -> create run envelope
  -> record run.created
  -> retrieve governed memory
  -> check policy
  -> call model or mock model
  -> receive model output and tool proposals
  -> broker tool proposals
  -> allow, deny, or require approval
  -> execute safe actions or pause risky actions
  -> generate evidence pack
  -> run eval
  -> capture feedback
  -> propose/admit memory if applicable
  -> record business outcome
  -> complete run
```

---

### Runtime Policy

Policy that executes during AI work, not merely before or after it.

---

## S

### Safety Boundary

A rule, control, or limitation that prevents unsafe behavior.

Examples:

* high-risk actions require approval,
* model cannot directly execute tools,
* memory writes require admission,
* policy unavailable means fail-closed,
* sensitive data must be redacted.

---

### Sanitize

A policy decision or transformation that modifies input, output, context, evidence, or tool results to reduce risk.

---

### Schema

A canonical structure defining data shape.

Aegis should define schemas for:

* runs,
* run events,
* memory records,
* memory candidates,
* tool manifests,
* tool proposals,
* tool calls,
* policy decisions,
* evidence packs,
* eval cases,
* feedback records,
* business outcomes.

---

### Scope

The boundary within which data, memory, policies, permissions, tools, or actions are valid.

Examples:

* tenant scope,
* user scope,
* workflow scope,
* tool scope,
* memory scope.

---

### Selective CQRS

Using CQRS where it improves clarity and control, without applying unnecessary ceremony everywhere.

Aegis uses selective CQRS.

---

### Semantic Memory

Memory about facts, concepts, entities, relationships, and stable knowledge.

Semantic memory should still be governed, scoped, sourced, and correctable.

---

### Sensitive Action

An action that may affect privacy, security, compliance, reputation, customers, external systems, money, legal obligations, or important business state.

Sensitive actions require runtime policy checks.

---

### Sensitive Data

Data requiring special handling.

Examples:

* personal information,
* customer confidential data,
* credentials,
* financial data,
* health data,
* legal data,
* proprietary business information.

---

### Service Boundary

A logical or physical boundary around a responsibility.

Aegis should define logical boundaries early and split physical services later only when justified.

---

### Source of Truth

See **Canonical Source of Truth**.

---

### Strategic Thesis

The core product thesis behind Aegis:

> The future bottleneck in business AI adoption is not model access. It is operational trust.

---

### Supersession

The process of replacing an outdated or incorrect record with a newer one while preserving history.

Memory supersession is especially important for correcting AI memory.

---

### Synthetic Data

Fake data used for testing, demos, evals, and examples.

Aegis should use synthetic data in early demos to avoid unnecessary privacy, compliance, and operational risk.

---

## T

### Tenant

A customer, organization, workspace, or logical ownership boundary.

Tenant identity is required for isolation, policy, memory scope, evidence, and auditability.

---

### Tenant Isolation

The guarantee that tenant-owned data, memory, tools, policies, evidence, and outcomes do not leak across tenants.

Aegis Law:

> No cross-tenant leakage.

---

### Trace

A connected execution path across services, model calls, tools, workers, and events.

Traces help explain how a run moved through the system.

---

### Trace ID

The identifier used to connect events, logs, model calls, tool calls, policy decisions, and evidence for a run.

---

### Trace Identity

The identity model connecting tenant, agent, run, and trace.

Minimum required identifiers:

* `tenant_id`,
* `agent_id`,
* `run_id`,
* `trace_id`.

---

### Trust Artifact

A structured artifact that helps prove or review trustworthiness.

Examples:

* Evidence Pack,
* eval report,
* policy decision record,
* approval record,
* memory provenance record,
* business outcome record,
* audit export.

---

### Trust Ladder

A staged model for increasing AI autonomy only when evidence, evals, policy, approvals, and outcomes justify it.

---

### Tool

An external or internal capability an AI workflow may want to use.

Examples:

* CRM lookup,
* email draft creation,
* email send,
* memory proposal,
* evidence generation,
* ticket creation,
* database query.

---

### Tool Adapter

An infrastructure adapter that connects Aegis to a specific tool or external system.

---

### Tool Broker

The component responsible for validating, authorizing, approval-gating, executing, denying, filtering, and recording tool calls.

Agents do not call tools directly.

---

### Tool Call

An actual execution or attempted execution of a tool.

A tool call should be linked to:

* tool proposal,
* run ID,
* tenant ID,
* policy decision,
* approval decision if applicable,
* result,
* timestamp,
* and evidence reference.

---

### Tool Execution Boundary

The controlled boundary where tool calls are authorized and executed.

Tool execution should not happen inside model output parsing or agent logic directly.

---

### Tool Governance

The practice of controlling tool use through manifests, validation, risk classes, policy decisions, approvals, execution boundaries, result filtering, and evidence.

---

### Tool Governance Context

The bounded context responsible for tool manifests, tool proposals, tool risk, broker decisions, tool calls, tool results, and audit records.

---

### Tool Governance Plane

The Aegis plane responsible for governing tool use.

It owns:

* tool registry,
* tool manifests,
* risk classes,
* input/output schemas,
* Tool Broker,
* policy checks,
* approval requirements,
* execution boundaries,
* tool result filtering,
* and evidence references.

---

### Tool Manifest

A declaration of a tool’s identity, purpose, input schema, output schema, risk class, permissions, policy requirements, and execution behavior.

---

### Tool Proposal

A model- or agent-suggested request to use a tool.

The model proposes.

The Tool Broker disposes.

---

### Tool Registry

The catalog of available tools and their manifests.

---

### Tool Result Filtering

The process of sanitizing or limiting tool output before it is returned to a model, user, evidence pack, or downstream system.

---

### Tool Risk Class

See **Risk Class**.

---

## V

### Vector Search

A search method that uses embeddings to find semantically related information.

Aegis may use vector search for retrieval, but vector similarity does not determine truth or permission.

---

### Versioning

The practice of tracking changes to artifacts over time.

Aegis should version:

* schemas,
* APIs,
* event contracts,
* workflows,
* prompts,
* policies,
* tool manifests,
* eval packs,
* agent configurations.

---

## W

### Wiki

The human-readable navigation and explanation layer for the project.

The wiki should help humans and AI agents understand the project, but the repository remains the canonical source of truth.

---

### Work Packet

A scoped unit of work with clear purpose, context, deliverables, tasks, acceptance criteria, and definition of done.

Work packets help humans and AI agents build Aegis without losing architectural direction.

---

### Workflow

A repeatable sequence of AI-assisted work.

In Aegis, workflows should be governed, versioned, evaluated, and connected to evidence and outcomes.

---

### Workflow Version

A specific version of a workflow definition.

Workflow changes should pass relevant evals and promotion gates before becoming active.

---

### Working Memory

Short-lived memory used during a single run or session.

Working memory may not need durable admission unless it becomes a candidate for longer-term memory.

---

## Canonical Phrases

These phrases should be used consistently across the project.

### Aegis governs AI work.

Aegis is not merely an agent runner.

It is the control plane around AI work.

---

### The model proposes; the platform disposes.

Models may suggest actions.

The platform decides what happens.

---

### Postgres stores truth. Vectors help find truth.

Vector search supports retrieval.

It does not replace governed records, provenance, evidence, or policy.

---

### No evidence, no trust.

If Aegis cannot explain what happened, it cannot prove reliability.

---

### No business-value claim without an outcome record.

Business value must be recorded, even if estimated.

---

### Memory is governed state, not a vector dump.

Memory must be scoped, sourced, admitted, corrected, expired, and auditable.

---

### Tools are where AI becomes useful and dangerous.

Tool use must be brokered, policy-checked, approval-gated when needed, recorded, and evidenced.

---

## Glossary Maintenance Rules

This glossary should be updated when:

* a new domain concept is introduced,
* a term becomes ambiguous,
* an ADR defines a new architectural concept,
* a schema introduces a new entity,
* a work packet depends on a term not yet defined,
* implementation reveals a better definition,
* or terminology changes across the project.

When updating this glossary:

1. prefer precise definitions over vague descriptions,
2. preserve existing canonical language unless a decision record changes it,
3. link related concepts where useful,
4. avoid vendor-specific definitions in domain terms,
5. keep product, architecture, schema, and wiki language aligned.

---

## North Star

Aegis exists to make AI work safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

The glossary should preserve the language needed to build that system clearly.