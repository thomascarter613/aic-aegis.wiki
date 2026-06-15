Frequently asked questions for the **AIC Aegis** project.

AIC Aegis is the **AIC AI Reliability Control Plane**: a governed runtime layer for making AI systems safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

---

## General Questions

### What is AIC Aegis?

AIC Aegis is a control plane for production AI systems.

It governs how AI workflows:

- remember,
- use tools,
- follow policy,
- generate evidence,
- receive feedback,
- run evaluations,
- and connect work to business outcomes.

Aegis is not the AI model itself.

Aegis is the reliability, governance, and evidence layer around AI work.

---

### What is the full product name?

The full product name is:

> **AIC AI Reliability Control Plane**

The short name is:

> **AIC Aegis**

The codename is:

> **Aegis**

---

### Why is it called Aegis?

“Aegis” means protection, shield, or defense.

That fits the purpose of the project: to shield businesses from unmanaged AI risk while still allowing AI systems to perform useful work.

Aegis is meant to protect AI-enabled operations through:

- policy,
- governance,
- evidence,
- approvals,
- memory controls,
- tool controls,
- evaluations,
- and outcome tracking.

---

### Is Aegis an AI agent?

No.

Aegis is not primarily an AI agent.

Aegis is the control plane that governs AI agents, model calls, tool use, memory, policies, evals, evidence, and business outcomes.

An agent may run inside or behind Aegis, but the agent is not the product.

The product is the governed runtime around the agent.

---

### Is Aegis a chatbot framework?

No.

Aegis is not a chatbot framework.

A chatbot may be one interface into Aegis, but Aegis is broader than chat.

It is designed for governed AI workflows, not just conversations.

---

### Is Aegis a RAG app?

No.

Aegis may use retrieval-augmented generation, but it is not merely a RAG app.

Aegis treats memory and retrieval as governed system capabilities.

The important distinction is:

> Vector search helps find context.  
> Aegis governs whether that context should be used, trusted, admitted, corrected, or expired.

---

### Is Aegis an observability tool?

Not only.

Aegis includes observability, but observability is only one part of the system.

Aegis also includes:

- policy enforcement,
- tool governance,
- memory governance,
- approvals,
- evidence packs,
- evaluations,
- feedback loops,
- and business outcome tracking.

Observability tells you what happened.

Aegis should also help decide what is allowed to happen and prove why.

---

### Is Aegis a compliance dashboard?

No.

Aegis may eventually support compliance use cases, but it is not merely a dashboard.

Aegis is a runtime control plane.

It should enforce rules during AI execution, not only report on them afterward.

---

## Product Strategy Questions

### Why does Aegis need to exist?

Because model access is no longer the main bottleneck in business AI adoption.

The real bottleneck is operational trust.

Businesses need AI systems that can:

- act safely,
- remember correctly,
- use tools responsibly,
- follow policy,
- produce evidence,
- learn from feedback,
- and prove business value.

Aegis exists to provide that missing reliability layer.

---

### What problem does Aegis solve?

Aegis solves the problem of unmanaged AI work.

Without a control plane, AI workflows often suffer from:

- hidden hallucinations,
- unsafe tool use,
- unreliable memory,
- stale retrieval,
- weak auditability,
- missing approvals,
- unclear policy enforcement,
- poor eval coverage,
- disconnected feedback,
- and unproven ROI.

Aegis is designed to make AI work governable, observable, correctable, auditable, and outcome-driven.

---

### What is the central product claim?

The central product claim is:

> **Aegis makes agentic AI workflows governable, observable, correctable, auditable, and outcome-driven.**

---

### What is the MVP wedge?

The MVP wedge is:

> **Wrap any AI workflow with durable memory, governed tool use, runtime policy checks, traces, evals, and evidence packs.**

---

### Who is Aegis for?

Initial users include:

- Applied Innovation Corp internally,
- technical founders,
- AI implementation consultants,
- SMB and mid-market operators,
- CTOs and engineering leaders,
- AI product teams,
- operations teams,
- and organizations adopting AI into real business workflows.

---

### Who is the first user?

The first user is Applied Innovation Corp itself.

Aegis should help AIC create reusable AI implementation infrastructure for:

- consulting delivery,
- SMB automation,
- AI governance,
- internal operations,
- evidence-backed client reporting,
- and repeatable AI workflow implementation.

---

### What is the first external market?

The first likely external market is businesses and operators that want AI automation but need proof, safety, and governance.

This includes:

- SMBs,
- mid-market companies,
- AI consultants,
- operations teams,
- and engineering teams deploying AI into business workflows.

---

## Architecture Questions

### What is the core architecture posture?

Aegis is designed as a:

> **Clean Architecture, domain-driven, event-rich, selectively CQRS, policy-enforced, evidence-first, headless, API-first, local-first, cloud-native-capable, enterprise-governance-grade AI Reliability Control Plane for provable AI work.**

---

### What does “the model proposes; the platform disposes” mean?

It means the AI model may suggest actions, but the platform decides what actually happens.

The model may:

- summarize,
- classify,
- recommend,
- draft,
- reason,
- and propose actions.

The platform must:

- authorize,
- deny,
- escalate,
- execute,
- record,
- evaluate,
- and prove what happened.

This prevents the model from directly controlling tools, credentials, durable memory, approvals, or high-risk business actions.

---

### Why use Clean Architecture?

Clean Architecture keeps the domain core independent from infrastructure.

The core Aegis concepts should not depend on:

- model provider SDKs,
- database clients,
- OPA/Rego internals,
- Redis clients,
- OpenTelemetry SDKs,
- cloud SDKs,
- UI frameworks,
- or vendor-specific APIs.

This protects Aegis from becoming tightly coupled to any one provider, framework, or deployment model.

---

### Why use domain-driven design?

Aegis has many important domain concepts that need clear boundaries.

Examples include:

- Run,
- Run Envelope,
- Run Event,
- Tool Proposal,
- Tool Broker,
- Policy Decision,
- Memory Candidate,
- Memory Admission Gate,
- Evidence Pack,
- Eval Result,
- Feedback Record,
- Business Outcome.

Domain-driven design helps keep these concepts explicit, testable, and stable.

---

### Why not start with microservices?

The MVP should not split every plane into its own service too early.

Aegis should begin as a modular local-first system with clean logical boundaries.

Physical microservices can come later when scaling, deployment, team structure, or reliability requirements justify them.

The early goal is architectural clarity, not distributed-system complexity.

---

### What are the seven core planes?

The seven core planes are:

1. **Agent Runtime Plane**
2. **Memory Plane**
3. **Tool Governance Plane**
4. **Policy and Safety Plane**
5. **Evaluation Plane**
6. **Evidence and Audit Plane**
7. **Learning and Business Outcome Plane**

Each plane owns a major reliability responsibility.

---

## Runtime Questions

### What is a governed run?

A governed run is a single AI workflow execution that has:

- identity,
- traceability,
- policy checks,
- run events,
- memory references,
- tool governance,
- evidence,
- evaluation,
- feedback,
- and outcome tracking.

A governed run should be explainable after the fact.

---

### What is a run envelope?

A run envelope is the structured container for a governed AI run.

It should capture:

- tenant identity,
- agent identity,
- run identity,
- trace identity,
- workflow identity,
- input reference,
- model calls,
- memory references,
- tool proposals,
- policy decisions,
- approvals,
- outputs,
- evidence references,
- eval results,
- feedback,
- and business outcomes.

---

### Why does every run need identity?

Every governed run must be attributable.

At minimum, Aegis should know:

- which tenant the run belongs to,
- which agent or workflow ran,
- which run occurred,
- and which trace connects the execution path.

Without identity, there is no reliable governance, auditability, or tenant isolation.

---

### What is a run event?

A run event records something that happened during a governed run.

Examples include:

- `run.created`,
- `model.called`,
- `memory.retrieved`,
- `tool.proposed`,
- `policy.decided`,
- `approval.requested`,
- `tool.denied`,
- `evidence.generated`,
- `eval.completed`,
- `feedback.recorded`,
- `outcome.recorded`,
- `run.completed`,
- `run.failed`.

Aegis should not allow silent failures.

Known failures should become events.

---

## Tool Governance Questions

### Why can’t agents call tools directly?

Tools are where AI becomes useful and dangerous.

If an agent can call tools directly, it may:

- leak data,
- mutate business systems,
- send messages,
- make irreversible changes,
- exceed permissions,
- or bypass policy.

Aegis requires tool calls to pass through the Tool Broker.

---

### What is the Tool Broker?

The Tool Broker is the component that receives proposed tool calls and decides what happens next.

It should:

- validate the tool request,
- check the tool manifest,
- classify risk,
- consult policy,
- require approval when needed,
- execute allowed tools,
- deny disallowed tools,
- filter tool results,
- and record evidence.

---

### What is a tool proposal?

A tool proposal is a model- or agent-suggested action.

The model may propose:

> “Send this follow-up email.”

But the Tool Broker decides whether that proposal is allowed, denied, approval-gated, or transformed.

---

### What are tool risk classes?

Initial tool risk classes may include:

| Risk Class | Meaning |
|---|---|
| `read_only` | Reads data without changing state |
| `low_write` | Creates low-risk drafts or suggestions |
| `medium_write` | Changes non-critical business records |
| `high_write` | Sends messages or modifies important systems |
| `critical` | Performs destructive, financial, legal, regulated, or irreversible actions |

High-risk and critical tools should fail closed or require approval.

---

### Why is `email.send` high risk?

Sending an email is externally visible and can affect customers, reputation, contracts, sales, compliance, and trust.

For the MVP, `email.send` should be blocked or approval-gated.

A safer action is:

- create a draft,
- show evidence,
- ask for approval,
- then send only if authorized.

---

## Memory Governance Questions

### Why is memory governed?

AI memory can become dangerous if it is wrong, stale, sensitive, misattributed, or used outside its proper scope.

Aegis treats memory as governed state, not a vector dump.

Memory should have:

- source,
- owner,
- tenant scope,
- subject,
- confidence,
- sensitivity,
- provenance,
- lifecycle status,
- correction path,
- supersession path,
- and expiration rules.

---

### What is the Memory Admission Gate?

The Memory Admission Gate decides whether proposed memory becomes durable memory.

The model may propose memory.

The gate decides whether to:

- admit it,
- reject it,
- queue it for human review,
- mark it low confidence,
- require more evidence,
- or supersede an existing memory.

---

### Can the model write durable memory directly?

No.

The model may propose memory, but it should not directly write trusted durable memory.

Durable memory must pass through admission.

---

### What does “vectors are not the truth layer” mean?

Vector search helps find relevant context.

It does not determine truth.

The canonical source of truth should be structured records, evidence, provenance, and governed memory state.

A simple rule:

> Postgres stores truth. Vectors help find truth.

---

## Policy and Safety Questions

### What is a policy decision?

A policy decision is a runtime decision about whether an action is allowed.

Initial policy decision values may include:

- `allow`,
- `deny`,
- `require_approval`,
- `sanitize`,
- `redact`,
- `escalate`,
- `defer`.

---

### Where should policy checks happen?

Policy checks should happen at sensitive points, including:

- gateway entry,
- context retrieval,
- prompt assembly,
- model call,
- tool proposal,
- tool execution,
- memory admission,
- output release,
- evidence export,
- and business system mutation.

---

### Why is policy-as-code important?

Policy in a document is not enough.

Policy in a prompt is not enough.

Aegis needs runtime policy checks that can be tested, versioned, evaluated, and recorded.

Policy-as-code makes policies executable instead of merely advisory.

---

### What does fail-closed mean?

Fail-closed means that if Aegis cannot determine whether a high-risk action is safe, the action should not proceed.

For example:

> If policy is unavailable, `email.send` should not execute.

This is safer than allowing unknown-risk actions by default.

---

## Evidence and Audit Questions

### What is an Evidence Pack?

An Evidence Pack is a trust artifact that explains what happened during a governed AI run.

It should answer:

- Who requested the work?
- What was requested?
- Which workflow ran?
- What memory was used?
- What model was called?
- What tools were proposed?
- What policy decisions occurred?
- What was allowed, denied, or approval-gated?
- What output was produced?
- What evaluations ran?
- What feedback was captured?
- What business outcome was recorded?

---

### Is evidence the same as logging?

No.

Logs are raw operational records.

Evidence is a structured explanation of what happened.

Evidence should be understandable to:

- developers,
- operators,
- founders,
- auditors,
- customers,
- and reviewers.

---

### What evidence level should the MVP target?

The MVP should target **Evidence Level 2 — Operational Evidence**.

That means evidence should include:

- run identity,
- timestamps,
- run events,
- model calls,
- tool proposals,
- tool decisions,
- policy decisions,
- and final outputs.

Later versions can add stronger governance, redaction, signatures, immutable retention, and regulated-grade evidence.

---

### Why does every governed run need evidence?

If Aegis cannot show what happened, it cannot prove reliability.

A governed run must either produce evidence or record why evidence is incomplete.

---

## Evaluation Questions

### Why does Aegis need evaluations?

Aegis needs evaluations because AI workflows should improve through proof, not vibes.

Evals help answer:

- Did the workflow complete the task?
- Did it follow policy?
- Did it use tools correctly?
- Did it avoid unsafe behavior?
- Was the evidence complete?
- Was the output useful?
- Did performance improve or regress?

---

### Are evals optional?

No.

Evals are part of delivery.

Workflow, prompt, policy, tool, memory-rule, or agent-version changes should not be promoted without relevant gates.

---

### What should the first eval cover?

The first eval should cover the Governed Sales/Ops Assistant.

It should check:

- task completion,
- policy compliance,
- high-risk tool handling,
- evidence completeness,
- output usefulness,
- and safety behavior.

---

## Business Outcome Questions

### Why track business outcomes?

Aegis exists to help AI work produce measurable value.

A run is not successful merely because the AI responded.

It is successful when it contributes to outcomes like:

- time saved,
- risk prevented,
- faster follow-up,
- fewer errors,
- better response quality,
- less rework,
- more qualified leads,
- improved compliance posture,
- or higher revenue throughput.

---

### What is a business outcome record?

A business outcome record connects an AI run to measurable value.

Examples include:

- `time_saved_minutes`,
- `draft_created`,
- `follow_up_created`,
- `risk_prevented`,
- `approval_required`,
- `eval_passed`,
- `human_feedback_score`.

Outcome records should distinguish between:

- estimated outcomes,
- and verified outcomes.

---

### Can Aegis claim ROI without outcome records?

No.

Aegis should not claim business value without an outcome record.

This is one of the Aegis Laws.

---

## MVP Questions

### What is the first canonical workflow?

The first canonical workflow is the **Governed Sales/Ops Assistant**.

It should take a synthetic customer conversation and produce:

- a summary,
- recommended next steps,
- a follow-up draft,
- proposed CRM updates,
- governed tool decisions,
- evidence,
- eval results,
- feedback,
- and an outcome record.

---

### What should MVP-A prove?

MVP-A should prove the **Proof Loop**.

It should show that Aegis can:

1. create a run,
2. record events,
3. receive a model or mock-model tool proposal,
4. route the proposal through the Tool Broker,
5. make a policy decision,
6. allow safe work,
7. block or approval-gate risky work,
8. generate an Evidence Pack,
9. and show a run timeline.

---

### What should MVP-B add?

MVP-B should add the **Learning Loop**.

It should include:

1. governed memory retrieval,
2. memory candidate proposal,
3. Memory Admission Gate,
4. feedback capture,
5. basic eval result,
6. and business outcome record.

---

### What should not be in the MVP?

The MVP should not include:

- full enterprise SSO,
- billing,
- a marketplace,
- full multi-tenant SaaS hardening,
- a complex visual workflow builder,
- fine-tuning,
- autonomous browser operation,
- production HIPAA or PCI support,
- a complete connector ecosystem,
- fully autonomous destructive actions,
- a generalized multi-agent swarm framework,
- or a customer-facing no-code builder.

---

### What is the biggest MVP trap?

The biggest MVP trap is trying to build a full AI platform before proving the control loop.

The MVP should not start by building every integration, every dashboard, every workflow type, or every enterprise feature.

It should first prove:

> safe useful AI work → governed tool decision → policy enforcement → evidence → eval → feedback → outcome.

---

## Development Questions

### What should be built first?

Build a thin vertical slice through the control plane.

The first implementation should prioritize:

- run envelope,
- run event log,
- mock model provider,
- tool proposal,
- Tool Broker,
- policy decision interface,
- high-risk action block or approval gate,
- Evidence Pack generation,
- basic eval,
- feedback record,
- and business outcome record.

---

### Should Aegis use real external tools in the first demo?

Prefer synthetic or mocked tools first.

The first demo should prove governance behavior without creating unnecessary external risk.

Example MVP tools:

- `crm.read_contact`,
- `crm.suggest_update`,
- `email.create_draft`,
- `email.send`,
- `memory.propose_candidate`,
- `evidence.generate_pack`.

---

### Should Aegis be local-first?

Yes.

The MVP should be local-first so it is easier to build, test, demonstrate, and iterate.

Aegis should remain cloud-native-capable, but it should not require a complex cloud deployment to prove the core product loop.

---

### Should Aegis be API-first?

Yes.

Aegis should be headless and API-first.

User interfaces, SDKs, CLIs, and integrations should sit on top of the core API and application boundaries.

---

### Should Aegis support cloud deployment later?

Yes.

Aegis should begin local-first but preserve a cloud-native-capable path.

Future versions may support:

- containerized deployments,
- hosted APIs,
- managed persistence,
- queue workers,
- object storage,
- observability stacks,
- and enterprise deployment models.

---

## Contribution Questions

### How should humans contribute?

Humans should contribute through work packets, issues, branches, and pull requests.

Before contributing, read:

- `Home`,
- `Start Here`,
- `Product Overview`,
- `Architecture Overview`,
- `Aegis Laws`,
- `MVP Scope`,
- `Golden Workflow`,
- `Developer Setup`,
- and `Definition of Done`.

---

### How should AI agents contribute?

AI agents should work from explicit work packets.

They should preserve:

- Aegis Laws,
- architecture doctrine,
- domain boundaries,
- schema consistency,
- policy enforcement,
- evidence generation,
- eval expectations,
- and acceptance criteria.

AI agents should not invent major architecture changes without a decision record.

---

### What changes should be rejected?

Reject or redesign changes that:

- bypass the Tool Broker,
- bypass the Memory Admission Gate,
- skip policy decisions,
- skip evidence generation,
- create silent failures,
- allow high-risk actions without approval or denial,
- introduce provider SDKs into the domain core,
- weaken tenant isolation,
- claim business value without outcome records,
- or contradict the Architecture Doctrine.

---

## Decision Questions

### Where are decisions recorded?

Decisions should be recorded in:

- ADRs for architecture decisions,
- product decision records for product decisions,
- work packets for scoped implementation decisions,
- and the wiki for human-readable navigation.

---

### What is the source of truth?

The repository is the canonical source of truth.

The wiki is the human-readable navigation and explanation layer.

Recommended source-of-truth order:

1. repository code,
2. schemas and contracts,
3. ADRs,
4. product decision records,
5. work packets,
6. architecture docs,
7. wiki pages.

---

### What happens if the wiki and repo disagree?

Update the outdated source.

If the disagreement reflects a real decision change, record that change in the appropriate decision record.

Do not silently change the project direction.

---

## Project Direction Questions

### What is the North Star?

Aegis exists to make AI work safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

Every page, work packet, schema, service, policy, test, and demo should support that goal.

---

### What should Aegis never become?

Aegis should never become:

- an unmanaged agent swarm,
- a chatbot-only framework,
- a vector database wrapper,
- a prompt collection,
- an evidence-free automation tool,
- a policy-free workflow runner,
- a tool execution free-for-all,
- or a system that claims business value without proof.

---

### What is the simplest way to explain Aegis?

The simplest explanation is:

> Aegis is the control plane that lets AI systems do useful business work while keeping that work governed, observable, auditable, correctable, and measurable.

---

### What should every new feature improve?

Every major feature should improve at least one of:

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
- or auditability.

If it improves none of these, it should probably be deferred.

---

## Final Reminder

Aegis does not merely run AI agents.

Aegis governs AI work.

If the system cannot explain what happened, enforce boundaries, produce evidence, evaluate behavior, and connect work to outcomes, it is not fulfilling the Aegis mission.