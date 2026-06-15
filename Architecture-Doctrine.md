Clean Architecture, DDD, event-rich, policy-enforced doctrine for **AIC Aegis**.

---

## Doctrine Statement

Aegis is a:

> Clean Architecture, domain-driven, event-rich, selectively CQRS, policy-enforced, evidence-first, headless, API-first, local-first, cloud-native-capable, enterprise-governance-grade AI Reliability Control Plane for provable AI work.

This doctrine should guide product design, implementation, documentation, work packets, tests, and AI agent contributions.

---

## Doctrine Purpose

The doctrine exists to prevent Aegis from drifting into:

* a chatbot app,
* an unmanaged agent framework,
* a vector database wrapper,
* a prompt collection,
* a brittle automation script,
* or an evidence-free AI demo.

Aegis must remain a control plane for governed AI work.

---

## Doctrine Pillars

## 1. Clean Architecture

The domain core must be independent of infrastructure.

The domain core should not depend on:

* model provider SDKs,
* database clients,
* OPA/Rego internals,
* Redis clients,
* OpenTelemetry SDKs,
* MCP SDK types,
* UI framework types,
* cloud SDKs.

Infrastructure depends inward.

The domain does not depend outward.

---

## 2. Domain-Driven Design

Aegis has important domain concepts that deserve explicit modeling.

Core domain concepts include:

* Run,
* Run Envelope,
* Run Event,
* Agent,
* Workflow,
* Memory Candidate,
* Memory Record,
* Memory Admission Gate,
* Tool Manifest,
* Tool Proposal,
* Tool Broker,
* Tool Call,
* Policy Decision,
* Approval Request,
* Evidence Pack,
* Eval Case,
* Eval Result,
* Feedback Record,
* Business Outcome.

These concepts should be modeled clearly and consistently.

---

## 3. Event-Rich Architecture

Aegis should record important behavior as events.

Core event families include:

* `run.*`,
* `model.*`,
* `memory.*`,
* `tool.*`,
* `policy.*`,
* `approval.*`,
* `evidence.*`,
* `eval.*`,
* `feedback.*`,
* `outcome.*`.

Aegis Law:

> No silent failure.

Known failures must become events.

---

## 4. Selective CQRS

Aegis should use command/query separation where it improves clarity.

Commands change state and enforce rules.

Queries assemble views, timelines, summaries, and reports.

CQRS should be applied selectively, not ceremonially.

---

## 5. Policy-Enforced Runtime

Policy must execute during AI work.

Policy in documents is not enough.

Policy in prompts is not enough.

Runtime policy checks should exist around:

* context retrieval,
* prompt assembly,
* model calls,
* tool proposals,
* tool execution,
* memory admission,
* output release,
* evidence export,
* and business system mutation.

---

## 6. Evidence-First Design

Evidence is a first-class product feature.

A governed run should produce an Evidence Pack or record why evidence is incomplete.

Evidence should explain:

* who requested work,
* what was requested,
* what model was called,
* what tools were proposed,
* what policy decisions occurred,
* what was allowed or denied,
* what outputs were produced,
* what evals ran,
* what feedback was captured,
* what outcome was recorded.

---

## 7. Headless and API-First

Aegis should not depend on a single UI.

The core product should expose clean APIs and application boundaries.

Possible clients include:

* admin UI,
* demo console,
* CLI,
* SDKs,
* webhooks,
* automation tools,
* AI coding agents,
* future hosted dashboard.

---

## 8. Local-First MVP

The MVP should be easy to run locally.

Local-first does not mean cloud-hostile.

It means the first useful version should not require complex cloud infrastructure.

---

## 9. Cloud-Native-Capable v1

Aegis should preserve a path toward cloud-native deployment.

Future versions may support:

* containers,
* workers,
* managed Postgres,
* queues,
* object storage,
* OpenTelemetry,
* policy services,
* tenant isolation,
* autoscaling,
* and hosted deployments.

---

## 10. Enterprise-Governance-Grade Direction

Even when the MVP is simple, the design should preserve a path toward enterprise governance.

That means Aegis should treat these as first-class concerns:

* identity,
* tenant scope,
* authorization,
* policy,
* approvals,
* evidence,
* auditability,
* evals,
* retention,
* risk,
* controls,
* and outcome records.

---

## Doctrine Decision Test

Before accepting a significant design, ask:

1. Does it preserve the Aegis Laws?
2. Does it keep the domain core clean?
3. Does it support governed runs?
4. Does it route tool use through the broker?
5. Does it prevent unmanaged memory writes?
6. Does it enforce runtime policy?
7. Does it generate evidence?
8. Does it improve evals, feedback, or outcomes?
9. Does it avoid premature microservices?
10. Does it keep the MVP local-first?

---

## Doctrine Summary

Aegis architecture exists to make AI work:

* identifiable,
* bounded,
* policy-governed,
* tool-safe,
* memory-governed,
* evidence-backed,
* evaluated,
* correctable,
* and outcome-measured.
