# AIC Aegis Wiki

Welcome to the **AIC Aegis** project wiki.

AIC Aegis is the MVP repository for the **AIC AI Reliability Control Plane**: a governed runtime layer for making AI systems reliable enough to operate inside real businesses.

Aegis exists to help Applied Innovation Corp build the software layer that makes AI work:

- identifiable,
- policy-governed,
- memory-governed,
- tool-safe,
- evidence-backed,
- evaluated,
- correctable,
- and connected to business outcomes.

Aegis is not merely a chatbot framework, prompt library, RAG app, observability tool, or compliance dashboard.

**Aegis governs AI work.**

---

## The Short Version

Aegis wraps AI workflows with:

- durable and governed memory,
- brokered tool execution,
- runtime policy checks,
- traceable run events,
- approval gates,
- evaluations,
- evidence packs,
- feedback loops,
- and business outcome records.

Its core product claim is:

> Aegis makes agentic AI workflows governable, observable, correctable, auditable, and outcome-driven.

The MVP wedge is:

> Wrap any AI workflow with durable memory, governed tool use, runtime policy checks, traces, evals, and evidence packs.

---

## Why Aegis Exists

Most organizations can now access powerful AI models.

That is no longer the main bottleneck.

The real bottleneck is **operational trust**.

Businesses need AI systems that can answer:

1. Who requested this work?
2. What was the AI asked to do?
3. Which agent or workflow handled it?
4. What context or memory was used?
5. What policy applied?
6. What tools were proposed?
7. Which tools were allowed, denied, or approval-gated?
8. What model was called?
9. What output was produced?
10. What human approvals occurred?
11. What business system changed?
12. What evidence proves it?
13. Was the result good?
14. What was learned?
15. Did it improve the business?

Aegis is being built to answer those questions.

---

## The Core Rule

The central operating principle of Aegis is:

> **The model proposes; the platform disposes.**

The model may summarize, classify, recommend, draft, and propose.

The platform decides, authorizes, executes, blocks, escalates, records, evaluates, and proves.

This means AI agents do not get direct control over durable memory, tools, credentials, policy decisions, high-risk actions, or business outcome claims.

Aegis sits between the AI system and the business.

---

## What Aegis Governs

Aegis is organized around seven core planes.

| Plane | Purpose |
|---|---|
| Agent Runtime Plane | Creates and executes governed AI runs |
| Memory Plane | Controls what AI remembers, retrieves, corrects, and admits |
| Tool Governance Plane | Brokers tool use and prevents unmanaged execution |
| Policy & Safety Plane | Enforces runtime policy decisions |
| Evaluation Plane | Scores behavior and protects workflow promotion |
| Evidence & Audit Plane | Produces proof of what happened |
| Learning & Business Outcome Plane | Converts feedback into improvement and measurable value |

The MVP should build a thin vertical slice through all seven planes rather than deeply implementing one plane in isolation.

---

## First Canonical Workflow

The first Aegis workflow is a **Governed Sales/Ops Assistant**.

The workflow should prove that Aegis can:

1. create a governed AI run,
2. retrieve allowed memory,
3. call a mock or real model,
4. receive proposed tool actions,
5. route those actions through the Tool Broker,
6. allow safe actions,
7. block or approval-gate risky actions,
8. generate an Evidence Pack,
9. run evaluations,
10. capture feedback,
11. admit or reject memory updates,
12. and record a business outcome.

The first demo should clearly show:

> AI tries to perform useful work.  
> Aegis lets safe work proceed.  
> Aegis blocks or escalates risky work.  
> Aegis explains why.  
> Aegis produces evidence.  
> Aegis records business value.

---

## Aegis Laws

The Aegis Laws are the constitutional rules of the system.

Future work packets, implementations, prompts, policies, schemas, tests, and demos should preserve them.

The most important laws are:

1. **The model proposes; the platform disposes.**
2. **No AI action without identity.**
3. **No tool execution without brokered authorization.**
4. **No durable memory without admission.**
5. **No sensitive action without policy.**
6. **No high-risk action without approval or denial.**
7. **No evidence-free governed run.**
8. **No unattributed output.**
9. **No silent failure.**
10. **No business-value claim without an outcome record.**
11. **No infrastructure dependency inside the domain core.**
12. **No cross-tenant leakage.**
13. **No unmanaged autonomy.**
14. **No promotion without proof.**
15. **No architecture without doctrine.**

If a law is violated, the system may still be software, but it is no longer Aegis.

---

## Architecture Posture

Aegis is designed as a:

> Clean Architecture, domain-driven, event-rich, selectively CQRS, policy-enforced, evidence-first, headless, API-first, local-first, cloud-native-capable, enterprise-governance-grade AI Reliability Control Plane for provable AI work.

The MVP should begin as a modular local-first system with logical service boundaries.

Physical microservices can come later.

The domain core should remain independent of provider SDKs, storage clients, cloud SDKs, UI frameworks, OpenTelemetry SDKs, OPA internals, and infrastructure-specific types.

---

## MVP Direction

The MVP is planning-first and contract-first.

The early implementation should prioritize:

- run envelope,
- run event log,
- trace identity,
- tool registry,
- tool manifest schema,
- Tool Broker,
- policy decision interface,
- base policy pack,
- memory candidate schema,
- Memory Admission Gate,
- evidence pack schema,
- evidence pack generator,
- eval case schema,
- feedback capture,
- business outcome event schema,
- and one canonical example workflow.

The first major build objective is not to create a general agent framework.

The objective is to create the control plane that governs agentic AI work.

---

## Recommended Reading Order

Start here:

1. [README](https://github.com/thomascarter613/aic-aegis/blob/main/README.md)
2. [Product Charter](https://github.com/thomascarter613/aic-aegis/blob/main/docs/product/WP-E0-001-product-charter.md)
3. [Architecture Overview](https://github.com/thomascarter613/aic-aegis/blob/main/docs/architecture/system-overview.md)
4. [Architecture Doctrine](https://github.com/thomascarter613/aic-aegis/blob/main/docs/architecture/architecture-doctrine.md)
5. [Aegis Laws](https://github.com/thomascarter613/aic-aegis/blob/main/docs/architecture/aegis-laws.md)
6. [System Glossary](https://github.com/thomascarter613/aic-aegis/blob/main/docs/architecture/system-glossary.md)
7. [Architecture Fitness Functions](https://github.com/thomascarter613/aic-aegis/blob/main/docs/architecture/architecture-fitness-functions.md)
8. [Architecture Decision Records](https://github.com/thomascarter613/aic-aegis/blob/main/docs/adrs/README.md)

---

## Current Project Status

Aegis is currently in the early product, architecture, and work-packet definition phase.

The repository is being shaped around:

- product charter,
- architecture doctrine,
- ADRs,
- system glossary,
- Aegis Laws,
- work packets,
- epics,
- schemas,
- contracts,
- and implementation-ready acceptance criteria.

This wiki should become the human-readable navigation layer for the project.

The repository remains the canonical source of truth.

---

## Useful Project Links

- [Repository](https://github.com/thomascarter613/aic-aegis)
- [Clone URL](https://github.com/thomascarter613/aic-aegis.git)
- [Issues](https://github.com/thomascarter613/aic-aegis/issues)
- [Pull Requests](https://github.com/thomascarter613/aic-aegis/pulls)
- [Actions](https://github.com/thomascarter613/aic-aegis/actions)

---

## Wiki Structure To Build Next

Recommended next wiki pages:

1. **Project Overview**
2. **Product Charter**
3. **Architecture Overview**
4. **Aegis Laws**
5. **System Glossary**
6. **Core Planes**
7. **MVP Scope**
8. **Golden Workflow**
9. **Work Packet Index**
10. **ADR Index**
11. **Evidence Packs**
12. **Memory Governance**
13. **Tool Governance**
14. **Policy Runtime**
15. **Evaluation Strategy**
16. **Business Outcome Tracking**
17. **Developer Setup**
18. **Contribution Guide**

---

## North Star

Aegis is for one job:

> Make AI work safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

Everything in the project should serve that goal.