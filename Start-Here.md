Welcome to the **AIC Aegis** wiki.

This page is the recommended entry point for anyone trying to understand, contribute to, review, or build the AIC Aegis project.

Aegis is the **AIC AI Reliability Control Plane**: a governed runtime layer for making AI systems safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

---

## What You Should Understand First

Aegis is not just an AI agent.

Aegis is not just a chatbot framework.

Aegis is not just a prompt library.

Aegis is not just a RAG app.

Aegis is not just an observability dashboard.

Aegis is the control plane that governs AI work.

Its purpose is to wrap AI workflows with:

- governed memory,
- brokered tool execution,
- runtime policy checks,
- approval gates,
- run events,
- evaluations,
- evidence packs,
- feedback loops,
- and business outcome records.

The simplest way to understand the product is this:

> **Aegis lets AI systems do useful work while making that work governable, observable, auditable, correctable, and measurable.**

---

## The Core Rule

The most important Aegis rule is:

> **The model proposes; the platform disposes.**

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

This rule keeps the AI model from directly controlling credentials, tools, durable memory, policy decisions, high-risk actions, or business outcome claims.

---

## Recommended Reading Path

Read the wiki in this order.

### 1. Project Foundation

Start with these pages to understand what Aegis is and why it exists:

1. [[Home]]
2. [[Product Overview]]
3. [[Product Charter]]
4. [[Mission and Vision]]
5. [[Strategic Thesis]]
6. [[MVP Scope]]

After this section, you should be able to answer:

- What is Aegis?
- Why does Aegis exist?
- What problem does it solve?
- What is the MVP trying to prove?
- What is intentionally out of scope?

---

### 2. Architecture Foundation

Next, read the architecture pages:

1. [[Architecture Overview]]
2. [[Architecture Doctrine]]
3. [[Aegis Laws]]
4. [[System Glossary]]
5. [[System Context]]
6. [[System Planes]]
7. [[Bounded Contexts]]
8. [[Clean Architecture Layers]]

After this section, you should be able to answer:

- How is Aegis structured?
- What are the system boundaries?
- What are the seven core planes?
- What are the constitutional rules of the system?
- Why does Aegis use Clean Architecture and domain-driven design?
- Why should infrastructure not leak into the domain core?

---

### 3. Runtime and Workflow Foundation

Then read the runtime pages:

1. [[Core Runtime Loop]]
2. [[Run Envelope]]
3. [[Run Events]]
4. [[Run Timeline]]
5. [[Trace Identity]]
6. [[Failure Handling]]
7. [[Approval Flow]]
8. [[Golden Workflow]]

After this section, you should be able to answer:

- What happens during a governed AI run?
- What is a run envelope?
- What events must be recorded?
- What identities must exist on every governed run?
- How does Aegis handle failures?
- How do approvals work?
- What is the first canonical workflow?

---

### 4. Core Governance Planes

Then read the pages for the major governance planes:

1. [[Agent Runtime Plane]]
2. [[Memory Plane]]
3. [[Tool Governance Plane]]
4. [[Policy and Safety Plane]]
5. [[Evaluation Plane]]
6. [[Evidence and Audit Plane]]
7. [[Learning and Business Outcome Plane]]

After this section, you should be able to answer:

- How does Aegis govern runtime execution?
- How does Aegis govern memory?
- How does Aegis govern tool use?
- How does Aegis enforce policy?
- How does Aegis evaluate AI behavior?
- How does Aegis prove what happened?
- How does Aegis connect feedback to business outcomes?

---

### 5. MVP Execution Pages

Then read the pages needed to build the first version:

1. [[MVP Scope]]
2. [[Golden Workflow]]
3. [[Sales Ops Assistant Demo]]
4. [[Run Envelope]]
5. [[Tool Broker]]
6. [[Tool Manifest Schema]]
7. [[Policy Decision Model]]
8. [[Evidence Pack]]
9. [[Eval Case Schema]]
10. [[Business Outcome Record Schema]]

After this section, you should be able to answer:

- What should be built first?
- What should not be built yet?
- What does the first demo need to prove?
- What schemas are required?
- What policy decisions are required?
- What evidence must be produced?
- What business outcome must be recorded?

---

### 6. Engineering and Contribution Pages

Before contributing code or asking an AI agent to modify the repo, read:

1. [[Developer Setup]]
2. [[Repository Structure]]
3. [[Testing Guide]]
4. [[CI Guide]]
5. [[Branching and PR Policy]]
6. [[AI Agent Contributor Guide]]
7. [[Architecture Review Checklist]]
8. [[Security Review Checklist]]
9. [[Definition of Done]]

After this section, you should be able to answer:

- How do I run the project locally?
- Where does each type of code or documentation belong?
- What checks must pass?
- How should branches and PRs work?
- What rules should AI agents follow?
- What does “done” mean?

---

## Essential Project Concepts

The following concepts appear throughout the project.

### Aegis

The short name for the AIC AI Reliability Control Plane.

### AI Reliability Control Plane

The operational layer that governs AI runs, memory, tools, policy, evidence, evaluations, feedback, and outcomes.

### Governed Run

A single AI workflow execution that has identity, traceability, policy checks, events, evidence, and outcome tracking.

### Run Envelope

The structured container for a governed AI run.

It should include identity, input, workflow, agent, model, policy, memory, tool, evidence, evaluation, feedback, and outcome references.

### Tool Broker

The component that receives proposed tool calls from an AI model or agent and decides whether they can be executed.

Agents do not call tools directly.

### Memory Admission Gate

The component that decides whether proposed memory becomes durable memory.

The model may propose memory, but it does not directly write trusted memory.

### Policy Decision

A runtime decision that determines whether an action is allowed, denied, approval-gated, sanitized, redacted, escalated, or deferred.

### Evidence Pack

A trust artifact that explains what happened during a governed run.

It should include enough information to understand the request, agent, model calls, memory references, tool calls, policy decisions, approvals, outputs, evals, feedback, and outcomes.

### Business Outcome Record

A structured record that connects AI work to business value.

Aegis should not claim business value without an outcome record.

---

## First Demo Mental Model

The first Aegis demo should be simple and powerful.

The target workflow is a **Governed Sales/Ops Assistant**.

A synthetic customer conversation enters the system.

Aegis should:

1. create a governed run,
2. attach tenant, agent, run, and trace identity,
3. retrieve allowed memory,
4. call a model or mock model,
5. receive a summary and proposed actions,
6. route tool proposals through the Tool Broker,
7. allow safe actions,
8. block or approval-gate risky actions,
9. generate an Evidence Pack,
10. run an evaluation,
11. capture feedback,
12. propose or admit memory updates,
13. record a business outcome,
14. and complete the run.

The demo should show:

> AI tries to perform useful work.  
> Aegis lets safe work proceed.  
> Aegis blocks or escalates risky work.  
> Aegis explains why.  
> Aegis produces evidence.  
> Aegis records business value.

---

## What To Build First

The earliest build should prioritize a thin vertical slice through the whole control plane.

Do not build a giant agent framework first.

Do not build a full SaaS platform first.

Do not build a complex UI first.

Do not build every integration first.

Build the proof loop.

### MVP-A — Proof Loop

MVP-A should prove:

1. a run can be created,
2. run events can be recorded,
3. a model or mock model can propose a tool action,
4. the Tool Broker can receive the proposal,
5. policy can allow, deny, or require approval,
6. safe actions can proceed,
7. risky actions can be blocked or approval-gated,
8. an Evidence Pack can be generated,
9. and the run timeline can be viewed.

### MVP-B — Learning Loop

MVP-B should add:

1. governed memory retrieval,
2. memory candidate proposal,
3. Memory Admission Gate,
4. feedback capture,
5. basic evaluation result,
6. and business outcome record.

---

## What Not To Do Yet

Avoid these traps early:

- Do not turn Aegis into a generic chatbot.
- Do not let the model directly execute tools.
- Do not let the model directly write durable memory.
- Do not skip policy enforcement.
- Do not skip evidence generation.
- Do not claim business value without outcome records.
- Do not split every plane into a separate microservice too early.
- Do not let provider SDKs leak into the domain core.
- Do not build a no-code workflow builder before the core runtime works.
- Do not optimize for enterprise complexity before the MVP proof loop exists.

---

## Source of Truth

The repository is the canonical source of truth.

The wiki is the human-readable navigation and explanation layer.

When the wiki and repository disagree, update the outdated source and preserve the decision trail.

Recommended source-of-truth order:

1. repository code,
2. schemas and contracts,
3. ADRs,
4. product decision records,
5. work packets,
6. architecture docs,
7. wiki pages.

---

## For Human Contributors

Before contributing:

1. read [[Home]],
2. read [[Product Overview]],
3. read [[Architecture Overview]],
4. read [[Aegis Laws]],
5. read [[Golden Workflow]],
6. read [[Developer Setup]],
7. read [[Definition of Done]],
8. and check the current [[Work Packet Index]].

Contributions should preserve the Aegis Laws.

A contribution that makes the system less governable, less auditable, less policy-enforced, less evidence-backed, or less outcome-measurable should be rejected or redesigned.

---

## For AI Agent Contributors

AI agents working on this repository must follow stricter rules.

Before making changes, an AI agent should understand:

1. the current work packet,
2. the target files,
3. the relevant Aegis Laws,
4. the architecture doctrine,
5. the expected acceptance criteria,
6. the existing schemas and contracts,
7. and the definition of done.

AI agents must not:

- invent architecture that contradicts the doctrine,
- bypass the Tool Broker,
- bypass the Memory Admission Gate,
- skip evidence records,
- skip policy decisions,
- introduce provider-specific dependencies into the domain core,
- create untracked business value claims,
- or silently change project direction.

---

## Suggested First Session

If this is your first time reading the project, use this session plan.

### Step 1 — Read

Read:

1. [[Home]]
2. [[Product Overview]]
3. [[Architecture Overview]]
4. [[Aegis Laws]]
5. [[MVP Scope]]
6. [[Golden Workflow]]

### Step 2 — Summarize

Write down answers to:

1. What is Aegis?
2. What is the first workflow?
3. What are the seven planes?
4. What is the core rule?
5. What must the MVP prove?

### Step 3 — Inspect

Review:

1. repository structure,
2. current work packets,
3. current ADRs,
4. open issues,
5. active branch,
6. current implementation status.

### Step 4 — Choose Work

Pick one active work packet.

Do not work randomly across the project.

### Step 5 — Validate

Before opening a PR or accepting AI-generated changes, verify:

1. tests pass,
2. architecture rules are preserved,
3. documentation is updated,
4. schemas are consistent,
5. evidence expectations are met,
6. and acceptance criteria are satisfied.

---

## Quick Navigation

| Area | Start With |
|---|---|
| Product | [[Product Overview]] |
| Architecture | [[Architecture Overview]] |
| Rules | [[Aegis Laws]] |
| MVP | [[MVP Scope]] |
| First workflow | [[Golden Workflow]] |
| Runtime | [[Core Runtime Loop]] |
| Memory | [[Memory Plane]] |
| Tools | [[Tool Governance Plane]] |
| Policy | [[Policy and Safety Plane]] |
| Evidence | [[Evidence Pack]] |
| Evals | [[Evaluation Strategy]] |
| Outcomes | [[Business Outcome Model]] |
| Development | [[Developer Setup]] |
| Work planning | [[Work Packet Index]] |
| Decisions | [[ADR Index]] |
| AI contributors | [[AI Agent Contributor Guide]] |

---

## North Star

Aegis exists to make AI work safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

Every page, work packet, issue, schema, service, policy, test, and demo should support that goal.