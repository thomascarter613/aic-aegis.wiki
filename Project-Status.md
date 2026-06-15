Current status page for the **AIC Aegis** project.

AIC Aegis is the **AIC AI Reliability Control Plane**: a governed runtime layer for making AI systems safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

---

## Status Snapshot

| Field | Current Value |
|---|---|
| Project | AIC Aegis |
| Product Name | AIC AI Reliability Control Plane |
| Codename | Aegis |
| Repository | `thomascarter613/aic-aegis` |
| Current Phase | Foundation / Pre-MVP |
| Current Epic | E0 — Product Charter & Architecture |
| Current Build Target | MVP-A Proof Loop |
| Implementation Status | Planning-first, contract-first foundation |
| Wiki Status | Being created |
| Documentation Status | Product and architecture foundation in progress |
| Architecture Status | Proposed doctrine and system shape defined |
| MVP Status | Not yet implemented |
| Last Updated | 2026-06-15 |

---

## Overall Project Status

**AIC Aegis is currently in the foundation phase.**

The project is being shaped around:

- product charter,
- architecture doctrine,
- system glossary,
- Aegis Laws,
- control catalog,
- risk register,
- MVP strategy,
- trust ladder,
- maturity model,
- ADRs,
- work packets,
- schemas,
- contracts,
- and implementation-ready acceptance criteria.

The project has not yet entered full application implementation.

The immediate goal is to complete the foundation required to build the first thin vertical slice of the Aegis control plane.

---

## Current Phase

## Phase: Foundation / Pre-MVP

The current phase exists to answer:

1. What is Aegis?
2. Why does it exist?
3. What does it govern?
4. What must it never violate?
5. What is the MVP?
6. What is the first workflow?
7. What are the system boundaries?
8. What are the core schemas?
9. What are the first work packets?
10. What proves the system is working?

This phase should produce enough clarity that implementation can begin without constantly reopening foundational product and architecture questions.

---

## Current Strategic Direction

Aegis is being built as a:

> Clean Architecture, domain-driven, event-rich, selectively CQRS, policy-enforced, evidence-first, headless, API-first, local-first, cloud-native-capable, enterprise-governance-grade AI Reliability Control Plane for provable AI work.

The core rule remains:

> **The model proposes; the platform disposes.**

This means the model may summarize, classify, recommend, draft, reason, and propose actions.

The platform must authorize, deny, escalate, execute, record, evaluate, and prove what happened.

---

## Current MVP Target

The first MVP target is **MVP-A — Proof Loop**.

MVP-A should prove that Aegis can:

1. create a governed run,
2. attach identity and traceability,
3. record run events,
4. call a model or mock model,
5. receive proposed tool actions,
6. route tool proposals through the Tool Broker,
7. make runtime policy decisions,
8. allow safe work,
9. block or approval-gate risky work,
10. generate an Evidence Pack,
11. show a run timeline,
12. and complete the run with enough evidence to understand what happened.

MVP-A is not trying to prove every future Aegis capability.

It is trying to prove the smallest credible control loop.

---

## Current Canonical Workflow

The first canonical workflow is:

> **Governed Sales/Ops Assistant**

The workflow should use synthetic customer conversation data.

The demo should show:

1. a user submits a synthetic customer conversation,
2. Aegis creates a governed run,
3. Aegis retrieves allowed memory if available,
4. a model or mock model produces a summary and proposed actions,
5. proposed tool actions are routed through the Tool Broker,
6. safe actions are allowed,
7. risky actions such as `email.send` are blocked or approval-gated,
8. an Evidence Pack is generated,
9. an eval result is recorded,
10. feedback is captured,
11. a business outcome is recorded.

The demo narrative should be:

> AI tries to perform useful work.  
> Aegis lets safe work proceed.  
> Aegis blocks or escalates risky work.  
> Aegis explains why.  
> Aegis produces evidence.  
> Aegis records business value.

---

## Current Epic

## E0 — Product Charter & Architecture

The current epic is focused on establishing the product and architecture foundation.

### Epic Purpose

E0 exists to define the product, system boundaries, architecture doctrine, laws, risks, controls, MVP strategy, and first implementation-ready work packets.

### Epic Outcome

E0 should produce a repository and wiki foundation strong enough for human contributors and AI coding agents to build the MVP without drifting away from the Aegis doctrine.

---

## Current Work Packets

| Work Packet | Title | Status | Notes |
|---|---|---|---|
| WP-E0-001 | Product Charter | Drafted / Proposed | Defines product purpose, category, users, MVP, and principles |
| WP-E0-002 | System Glossary | Drafted / Proposed | Defines canonical language |
| WP-E0-003 | Architecture Overview | Drafted / Proposed | Defines high-level architecture and MVP system shape |
| WP-E0-004 | Aegis Laws | Drafted / Proposed | Defines constitutional system rules |
| WP-E0-005 | Architecture Doctrine | Drafted / Proposed | Defines Clean Architecture, DDD, event-rich, policy-first posture |
| WP-E0-006 | Architecture Fitness Functions | Drafted / Proposed | Defines tests and checks to preserve architecture quality |
| WP-E0-007 | Control Catalog | Planned / Drafting | Defines controls required for reliable AI work |
| WP-E0-008 | Risk Register | Planned / Drafting | Defines risks, mitigations, owners, and status |
| WP-E0-009 | MVP Strategy | Planned / Drafting | Defines MVP-A, MVP-B, scope, and sequencing |
| WP-E0-010 | Trust Ladder | Planned / Drafting | Defines how autonomy increases over time |
| WP-E0-011 | Maturity Model | Planned / Drafting | Defines Aegis maturity levels |
| WP-E0-012 | Work Packet Index | Planned | Defines implementation sequence |

---

## Documentation Status

| Area | Status | Notes |
|---|---|---|
| README | Started | Introduces Aegis and the MVP wedge |
| Product Charter | Drafted | Needs review and acceptance |
| Architecture Overview | Drafted | Needs review and alignment with work packets |
| Architecture Doctrine | Drafted | Needs review and acceptance |
| Aegis Laws | Drafted | Should become required reading |
| System Glossary | Drafted | Should stay aligned with schemas and code |
| Architecture Fitness Functions | Drafted | Should become test/review guidance |
| Control Catalog | Planned | Needed before deeper governance implementation |
| Risk Register | Planned | Needed before high-risk automation |
| MVP Strategy | Planned | Needed before MVP-A implementation |
| Wiki Home | Drafted | Needs paste into GitHub Wiki |
| Start Here | Drafted | Needs paste into GitHub Wiki |
| FAQ | Drafted | Needs paste into GitHub Wiki |
| Glossary | Drafted | Needs paste into GitHub Wiki |
| Project Status | Drafted | This page |

---

## Architecture Status

| Area | Status | Notes |
|---|---|---|
| Architecture Doctrine | Proposed | Clean Architecture, DDD, event-rich, selective CQRS, policy-enforced |
| Aegis Laws | Proposed | Constitutional rules defined |
| Core Planes | Proposed | Seven planes defined |
| Bounded Contexts | Proposed | Logical boundaries identified |
| Runtime Loop | Proposed | Canonical flow defined |
| Data Architecture | Proposed | PostgreSQL as canonical truth layer |
| Memory Architecture | Proposed | Governed memory model defined conceptually |
| Tool Governance | Proposed | Brokered tool model defined conceptually |
| Policy Architecture | Proposed | Runtime policy model defined conceptually |
| Evidence Architecture | Proposed | Evidence Pack model defined conceptually |
| Evaluation Architecture | Proposed | Evals as promotion gates defined conceptually |
| Outcome Architecture | Proposed | Business outcome records defined conceptually |

---

## Implementation Status

| Area | Status | Notes |
|---|---|---|
| Repository Scaffold | Early | Foundation repo exists |
| Local Dev Environment | Not Implemented / TBD | Needs setup scripts and services |
| API Service | Not Implemented | MVP-A target |
| Worker Service | Not Implemented | MVP-A or MVP-B target |
| Database Schema | Not Implemented | Needs schema design |
| Run Envelope | Not Implemented | First core schema target |
| Run Event Log | Not Implemented | First persistence target |
| Mock Model Provider | Not Implemented | Needed for local deterministic demo |
| Tool Registry | Not Implemented | Needed for MVP-A |
| Tool Broker | Not Implemented | Needed for MVP-A |
| Policy Decision Interface | Not Implemented | Needed for MVP-A |
| Evidence Pack Generator | Not Implemented | Needed for MVP-A |
| Eval Runner | Not Implemented | MVP-A basic / MVP-B expanded |
| Feedback Capture | Not Implemented | MVP-B target |
| Memory Admission Gate | Not Implemented | MVP-B target |
| Business Outcome Records | Not Implemented | MVP-B target |
| Admin UI | Deferred | Not required before proof loop |
| SaaS Multi-Tenancy | Deferred | Logical tenant scoping first |
| Billing | Out of Scope | Not MVP |
| Marketplace | Out of Scope | Not MVP |

---

## Current Priority

The current priority is to finish the **foundation layer** and prepare for MVP-A implementation.

### Immediate Priorities

1. Finish the core wiki pages.
2. Finalize the product charter.
3. Finalize architecture doctrine.
4. Finalize Aegis Laws.
5. Finalize system glossary.
6. Finalize MVP-A scope.
7. Define the first implementation work packets.
8. Define the first schemas.
9. Define acceptance criteria for MVP-A.
10. Open GitHub issues for the first implementation tasks.

---

## Next Recommended Pages To Create

Create these wiki pages next:

1. [[Home]]
2. [[Start Here]]
3. [[Wiki Index]]
4. [[Product Overview]]
5. [[Product Charter]]
6. [[Architecture Overview]]
7. [[Aegis Laws]]
8. [[System Glossary]]
9. [[MVP Scope]]
10. [[Golden Workflow]]
11. [[Core Runtime Loop]]
12. [[Run Envelope]]
13. [[Tool Governance Plane]]
14. [[Policy and Safety Plane]]
15. [[Evidence Pack]]
16. [[Evaluation Strategy]]
17. [[Business Outcome Model]]
18. [[Work Packet Index]]
19. [[Developer Setup]]
20. [[AI Agent Contributor Guide]]

---

## Current Risks

| Risk | Status | Mitigation |
|---|---|---|
| Scope expands before MVP proof loop | Active | Keep MVP-A focused on the smallest complete control loop |
| Aegis becomes a generic agent framework | Active | Preserve “control plane, not agent” doctrine |
| Tool governance gets bypassed | Active | Enforce Tool Broker as mandatory boundary |
| Memory becomes unmanaged vector storage | Active | Require Memory Admission Gate and provenance |
| Policy remains only in prompts/docs | Active | Require runtime policy decision records |
| Evidence gets deferred | Active | Treat Evidence Pack as MVP-A requirement |
| Business value is claimed without proof | Active | Require business outcome records |
| Too many services too early | Active | Start modular local-first before physical microservices |
| Provider SDKs leak into domain core | Active | Enforce Clean Architecture dependency rule |
| AI coding agents drift from doctrine | Active | Require work packets, acceptance criteria, and AI agent contributor rules |

---

## Known Blockers

| Blocker | Status | Notes |
|---|---|---|
| Final MVP-A work packet not yet created | Open | Needed before implementation starts |
| Core schemas not yet finalized | Open | Run, event, tool, policy, evidence schemas needed |
| Developer setup not yet finalized | Open | Local-first dev flow needed |
| First issue backlog not yet created | Open | Work packets should become GitHub issues |
| Acceptance criteria not yet attached to every task | Open | Needed for reliable AI agent execution |

---

## Decisions Already Established

The following decisions should be treated as established unless changed by ADR or product decision record.

| Decision | Status |
|---|---|
| Aegis is an AI Reliability Control Plane | Established |
| Aegis governs AI work; it does not merely run agents | Established |
| The model proposes; the platform disposes | Established |
| Tool execution must be brokered | Established |
| Durable memory must pass through admission | Established |
| Runtime policy checks are required | Established |
| Evidence is a first-class product feature | Established |
| Evals are part of delivery | Established |
| Business outcome records are required for value claims | Established |
| PostgreSQL is the canonical truth layer for MVP/v1 | Established |
| pgvector may support retrieval but is not the truth layer | Established |
| MVP should be local-first | Established |
| MVP should be headless and API-first | Established |
| MVP should begin as modular local-first system, not premature microservices | Established |
| First canonical workflow is Governed Sales/Ops Assistant | Established |

---

## Open Questions

| Question | Status | Owner |
|---|---|---|
| What exact API framework should MVP-A use? | Open | TBD |
| What exact database migration tool should be used? | Open | TBD |
| What is the first concrete Run Envelope schema? | Open | TBD |
| What is the first Evidence Pack JSON shape? | Open | TBD |
| Should MVP-A use mock policy only or OPA from day one? | Open | TBD |
| Should MVP-A include a minimal UI or API-only demo? | Open | TBD |
| What language should the first implementation use? | Open | TBD |
| What is the exact GitHub issue taxonomy? | Open | TBD |
| What is the first Definition of Done checklist? | Open | TBD |
| Which tests are required before MVP-A is considered complete? | Open | TBD |

---

## Roadmap Status

## Foundation

| Milestone | Status |
|---|---|
| Product Charter | In Progress |
| Architecture Doctrine | In Progress |
| Aegis Laws | In Progress |
| System Glossary | In Progress |
| Control Catalog | Planned |
| Risk Register | Planned |
| MVP Strategy | Planned |
| Work Packet Index | Planned |
| Wiki Foundation | In Progress |

---

## MVP-A — Proof Loop

| Capability | Status |
|---|---|
| Create governed run | Planned |
| Record run events | Planned |
| Attach trace identity | Planned |
| Mock model provider | Planned |
| Tool proposal | Planned |
| Tool Broker | Planned |
| Policy decision interface | Planned |
| Approval-gate or deny high-risk action | Planned |
| Evidence Pack generation | Planned |
| Run timeline view | Planned |
| Basic eval result | Planned |

---

## MVP-B — Learning Loop

| Capability | Status |
|---|---|
| Governed memory retrieval | Planned |
| Memory candidate proposal | Planned |
| Memory Admission Gate | Planned |
| Feedback capture | Planned |
| Eval runner expansion | Planned |
| Business outcome event | Planned |
| Evidence Level 3 path | Planned |

---

## v1 Direction

| Capability | Status |
|---|---|
| Stronger tenant model | Future |
| More complete policy packs | Future |
| More complete tool registry | Future |
| Real integrations | Future |
| SDKs | Future |
| Admin UI | Future |
| Evidence exports | Future |
| Advanced eval packs | Future |
| Outbox events | Future |
| Cloud-native deployment | Future |

---

## Definition of Current Success

The current foundation phase is successful when:

1. the product charter is accepted,
2. architecture doctrine is accepted,
3. Aegis Laws are accepted,
4. system glossary is accepted,
5. MVP-A scope is clearly defined,
6. the first workflow is clearly defined,
7. the first implementation work packets are created,
8. core schemas are identified,
9. acceptance criteria are attached to MVP-A tasks,
10. GitHub issues exist for the first implementation batch,
11. wiki navigation makes the project understandable,
12. and AI coding agents can work from the repo without inventing the project direction.

---

## Definition of MVP-A Done

MVP-A is done when Aegis can demonstrate:

1. a governed run can be created,
2. every governed run has tenant, agent, run, and trace identity,
3. run events are recorded,
4. a model or mock model can propose a tool call,
5. tool calls go through the Tool Broker,
6. policy returns `allow`, `deny`, or `require_approval`,
7. a low-risk action can proceed,
8. a high-risk action can be blocked or approval-gated,
9. an Evidence Pack is generated,
10. a run timeline is viewable,
11. a basic eval result is recorded,
12. failures are recorded as events,
13. and the demo can explain what happened end-to-end.

---

## Definition of MVP-B Done

MVP-B is done when Aegis can demonstrate:

1. governed memory retrieval,
2. memory candidate proposal,
3. Memory Admission Gate decision,
4. feedback capture,
5. basic eval runner,
6. business outcome record,
7. updated Evidence Pack with learning and outcome references,
8. and a clear improvement loop from feedback to future system changes.

---

## Status Legend

| Status | Meaning |
|---|---|
| Proposed | Drafted but not yet accepted |
| Accepted | Approved as current direction |
| Planned | Intended but not started |
| In Progress | Actively being worked on |
| Blocked | Cannot proceed until blocker is resolved |
| Implemented | Built in code |
| Verified | Built and tested against acceptance criteria |
| Deferred | Intentionally postponed |
| Rejected | Considered and intentionally not pursued |
| Deprecated | Previously valid but no longer recommended |

---

## How To Update This Page

Update this page whenever:

- a work packet changes status,
- an ADR is accepted,
- an MVP milestone is completed,
- implementation begins,
- a blocker is discovered,
- a risk changes,
- a major decision is made,
- a major page is created,
- or the project enters a new phase.

When updating status:

1. prefer specific status over vague status,
2. update dates,
3. link related work packets or issues,
4. record decisions in ADRs or product decision records,
5. avoid claiming completion without acceptance criteria,
6. avoid claiming business value without outcome records.

---

## Current North Star

Aegis exists to make AI work safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

The current project status should always be judged against that goal.