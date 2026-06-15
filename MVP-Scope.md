What is included and excluded from the AIC Aegis MVP.

---

## MVP Purpose

The MVP should prove that Aegis can govern a useful AI workflow from request to evidence.

It should not try to become a full AI platform on day one.

The MVP should prove the smallest credible version of the Aegis control plane.

---

## MVP Wedge

The MVP wedge is:

> Wrap any AI workflow with durable memory, governed tool use, runtime policy checks, traces, evals, and evidence packs.

---

## MVP Strategy

The MVP should be built in two stages:

1. **MVP-A — Proof Loop**
2. **MVP-B — Learning Loop**

MVP-A proves that Aegis can govern a run and produce evidence.

MVP-B adds memory, feedback, eval expansion, and outcome tracking.

---

## MVP-A — Proof Loop

MVP-A should prove:

1. a governed run can be created,
2. every run has identity,
3. run events can be recorded,
4. a model or mock model can propose tool actions,
5. tool proposals route through the Tool Broker,
6. policy decisions can allow, deny, or require approval,
7. low-risk actions can proceed,
8. high-risk actions can be blocked or approval-gated,
9. an Evidence Pack can be generated,
10. a run timeline can be viewed,
11. failures are recorded as events,
12. the whole run can be explained.

---

## MVP-A Required Capabilities

MVP-A includes:

| Capability | Required |
|---|---|
| Run Envelope | Yes |
| Run Event Log | Yes |
| Trace Identity | Yes |
| Mock Model Provider | Yes |
| Tool Proposal | Yes |
| Tool Registry | Yes |
| Tool Manifest | Yes |
| Tool Broker | Yes |
| Policy Decision Interface | Yes |
| High-Risk Action Block or Approval Gate | Yes |
| Evidence Pack Generator | Yes |
| Basic Run Timeline | Yes |
| Basic Eval Result | Recommended |
| Feedback Capture | Optional |
| Business Outcome Record | Optional but strongly recommended |

---

## MVP-B — Learning Loop

MVP-B should add:

1. governed memory retrieval,
2. memory candidate proposal,
3. Memory Admission Gate,
4. memory admission decision,
5. feedback capture,
6. basic eval runner,
7. business outcome event,
8. evidence with learning and outcome references.

---

## MVP-B Required Capabilities

MVP-B includes:

| Capability | Required |
|---|---|
| Governed Memory Retrieval | Yes |
| Memory Candidate Schema | Yes |
| Memory Admission Gate | Yes |
| Feedback Record | Yes |
| Eval Case Schema | Yes |
| Eval Runner | Yes |
| Business Outcome Record | Yes |
| Evidence Pack Level 3 Path | Recommended |
| Memory Correction | Basic |
| Memory Supersession | Basic |

---

## First Canonical Workflow

The first canonical workflow is:

> **Governed Sales/Ops Assistant**

The workflow should use synthetic customer conversation data.

It should demonstrate:

1. conversation submission,
2. run creation,
3. memory retrieval if available,
4. summary generation,
5. follow-up draft generation,
6. CRM update proposal,
7. email send proposal,
8. tool governance,
9. policy decision,
10. approval or block for high-risk action,
11. evidence generation,
12. eval result,
13. feedback capture,
14. outcome record.

---

## MVP Synthetic Tools

Initial tools should be synthetic or mocked.

Recommended MVP tools:

| Tool | Risk Class | MVP Behavior |
|---|---|---|
| `crm.read_contact` | `read_only` | allowed when policy permits |
| `crm.suggest_update` | `low_write` | creates suggestion, does not mutate real CRM |
| `email.create_draft` | `low_write` | creates draft or mock draft |
| `email.send` | `high_write` | blocked or approval-gated |
| `memory.propose_candidate` | `medium_write` | proposes memory, does not admit directly |
| `evidence.generate_pack` | `system` | generates Evidence Pack |

---

## MVP Evidence Target

The MVP should target:

> **Evidence Level 2 — Operational Evidence**

This means the Evidence Pack should include:

- run identity,
- timestamps,
- run events,
- model call references,
- tool proposals,
- tool decisions,
- policy decisions,
- approval status if applicable,
- final output,
- and basic eval result if available.

---

## In Scope for MVP

The MVP includes:

- local-first runtime,
- API-first design,
- run envelope,
- run event log,
- trace identity,
- model/mock model adapter,
- tool registry,
- tool manifests,
- tool proposal flow,
- Tool Broker,
- policy decision interface,
- approval-gate or block for high-risk actions,
- Evidence Pack schema,
- Evidence Pack generation,
- run timeline,
- basic eval,
- basic feedback,
- business outcome event,
- synthetic demo workflow.

---

## Out of Scope for MVP

The MVP excludes:

- enterprise SSO,
- billing,
- marketplace,
- full production SaaS hardening,
- full multi-tenant enterprise controls,
- complex UI,
- visual workflow builder,
- complete connector ecosystem,
- real destructive actions,
- autonomous browser operation,
- fine-tuning,
- production HIPAA or PCI support,
- regulated-grade compliance claims,
- generalized multi-agent swarm,
- large-scale distributed architecture.

---

## MVP Definition of Done

The MVP is done when Aegis can demonstrate:

1. a governed run from start to finish,
2. identity and traceability,
3. event recording,
4. model or mock model output,
5. tool proposal and brokered decision,
6. runtime policy result,
7. safe action allowed,
8. risky action blocked or approval-gated,
9. evidence generated,
10. basic eval recorded,
11. feedback captured,
12. outcome recorded,
13. run timeline viewable,
14. and the entire workflow explainable.

---

## MVP North Star

The MVP should prove:

> AI can do useful business work while Aegis governs the risks, records the decisions, produces the evidence, and measures the outcome.
