Where Aegis sits between users, agents, models, tools, policy, memory, and business systems.

---

## Purpose

This page explains the system environment around AIC Aegis.

Aegis is not isolated.

It sits between people, applications, AI agents, models, tools, memory stores, policy systems, evidence consumers, and business systems.

Aegis governs the AI work that flows through those systems.

---

## High-Level Context

```text
Users / Operators / Developers / AI Agents
        |
        v
Applications / SDKs / CLI / Admin UI / Webhooks
        |
        v
Aegis API / Gateway
        |
        v
Aegis Runtime
        |
        +--> Model Providers
        +--> Memory Stores
        +--> Tool Broker
        +--> Policy Engine
        +--> Approval System
        +--> Evidence Generator
        +--> Eval Runner
        +--> Feedback Capture
        +--> Outcome Recorder
        |
        v
Business Systems / Audit Records / Reports / Dashboards
```

---

## Aegis Role

Aegis is responsible for governing AI work.

It should:

* create governed runs,
* attach identity,
* manage runtime flow,
* route tool proposals,
* enforce policy,
* govern memory,
* record events,
* generate evidence,
* run evals,
* capture feedback,
* and record outcomes.

Aegis is not required to own every model, tool, or business system.

It owns the control layer.

---

## External Actors

| Actor              | Relationship to Aegis                                       |
| ------------------ | ----------------------------------------------------------- |
| User               | Requests AI-assisted work                                   |
| Operator           | Reviews outputs, approvals, and evidence                    |
| Developer          | Builds workflows, tools, policies, and evals                |
| AI Agent           | Proposes actions and produces outputs                       |
| Admin              | Configures policies, tools, workflows, and users            |
| Auditor / Reviewer | Reviews evidence and decisions                              |
| AI Coding Agent    | May contribute implementation under work-packet constraints |

---

## External Systems

| System           | Role                                       |
| ---------------- | ------------------------------------------ |
| Model Provider   | Provides model responses                   |
| Memory Store     | Stores governed memory and retrieval data  |
| Vector Search    | Helps find relevant memory or context      |
| Policy Engine    | Evaluates policy decisions                 |
| Business Tools   | CRM, email, ticketing, storage, docs, etc. |
| Approval System  | Captures human or system approvals         |
| Evidence Store   | Stores Evidence Packs and audit artifacts  |
| Eval System      | Runs and records evaluations               |
| Telemetry System | Captures traces, logs, and metrics         |

---

## Aegis Boundary

Inside the Aegis boundary:

* run lifecycle,
* run envelope,
* run events,
* tool proposals,
* Tool Broker decisions,
* policy decision records,
* memory admission decisions,
* evidence pack generation,
* eval results,
* feedback records,
* outcome records.

Outside the Aegis boundary:

* external model internals,
* external CRM internals,
* external email system internals,
* external storage internals,
* external policy engine implementation,
* cloud provider internals.

Aegis integrates with external systems through adapters.

---

## Trust Boundary

Aegis should treat external systems as untrusted until validated.

Examples:

* model output is not automatically trusted,
* tool proposals are not automatically executed,
* memory candidates are not automatically admitted,
* tool results may require filtering,
* external data may require classification,
* policy decisions must be recorded.

---

## Data Flow Summary

```text
User Request
  -> Aegis Gateway
  -> Run Envelope Created
  -> Policy and Context Checks
  -> Governed Memory Retrieval
  -> Model Call
  -> Tool Proposals
  -> Tool Broker
  -> Policy Decision
  -> Approval / Execution / Denial
  -> Evidence Pack
  -> Eval Result
  -> Feedback
  -> Business Outcome
```

---

## System Context Rules

1. Aegis governs work; it does not blindly trust agents.
2. Models propose; platform disposes.
3. Tool execution must cross the Tool Broker boundary.
4. Durable memory must cross the Memory Admission Gate.
5. Sensitive actions must cross policy checkpoints.
6. High-risk actions must be denied or approval-gated.
7. Evidence must be produced for governed runs.
8. Business value claims require outcome records.

---

## North Star

Aegis sits between AI capability and business impact.

Its job is to make that path governed, observable, auditable, correctable, and measurable.
