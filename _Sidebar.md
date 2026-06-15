## 0. Core Navigation Pages

| Page | Purpose |
|---|---|
| **Home** | Main project landing page |
| **Start Here** | Reading path for new contributors, AI agents, and future maintainers |
| **Wiki Index** | Full table of contents |
| **Project Status** | Current maturity, active epic, active work packets, blockers |
| **Glossary** | Canonical definitions for Aegis terms |
| **FAQ** | Repeated questions and project clarifications |

---

## 1. Product Foundation

| Page | Purpose |
|---|---|
| **Product Overview** | What Aegis is, what it is not, and why it exists |
| **Product Charter** | Wiki version of WP-E0-001 |
| **Mission and Vision** | Long-term reason for the product |
| **Strategic Thesis** | Why operational trust is the AI adoption bottleneck |
| **Product Category** | AI Reliability Control Plane category definition |
| **Target Users** | Internal users, SMB users, technical users, enterprise users |
| **Buyer Personas** | Founder/operator, CTO, SMB ops leader, AI consultant |
| **Primary Use Cases** | The jobs Aegis should support |
| **Non-Goals** | What Aegis should not become |
| **MVP Scope** | What is in and out of the MVP |
| **Product Principles** | The core product rules and constraints |
| **Success Metrics** | How Aegis will know it is working |
| **Business Outcome Model** | How Aegis connects AI work to business value |

---

## 2. Architecture Foundation

| Page | Purpose |
|---|---|
| **Architecture Overview** | High-level system architecture |
| **Architecture Doctrine** | Clean Architecture, DDD, event-rich, policy-enforced doctrine |
| **Aegis Laws** | Constitutional system rules |
| **Architecture Fitness Functions** | Tests that protect architecture quality |
| **System Context** | Where Aegis sits between users, agents, tools, policies, memory, and business systems |
| **System Planes** | Overview of the seven planes |
| **Bounded Contexts** | Runtime, Memory, Tool Governance, Policy, Evidence, Evaluation, Feedback, Outcome, Identity |
| **Clean Architecture Layers** | Domain core, application layer, adapters, interfaces |
| **Ports and Adapters** | Boundary design and dependency rules |
| **Selective CQRS** | Where commands and queries should separate |
| **Event Architecture** | Run events, domain events, outbox, projections |
| **Data Architecture** | PostgreSQL, pgvector, schemas, data ownership |
| **Deployment Architecture** | MVP local-first deployment and future cloud-native shape |
| **Modular Monolith First** | Why not split every plane into a microservice immediately |
| **Cloud-Native v1 Path** | How Aegis can evolve beyond local-first MVP |

---

## 3. Core Plane Pages

| Page | Purpose |
|---|---|
| **Agent Runtime Plane** | Run lifecycle, run envelope, orchestration, state transitions |
| **Memory Plane** | Governed memory, retrieval, candidates, admission, correction |
| **Tool Governance Plane** | Tool registry, manifests, broker, approvals, risk classes |
| **Policy and Safety Plane** | Runtime policy decisions, allow/deny/approval/redaction |
| **Evaluation Plane** | Eval cases, eval packs, eval runs, promotion gates |
| **Evidence and Audit Plane** | Evidence packs, audit trail, trust artifacts |
| **Learning and Business Outcome Plane** | Feedback, learning loops, outcome measurement |

---

## 4. Runtime and Workflow Pages

| Page | Purpose |
|---|---|
| **Core Runtime Loop** | Request → run → policy → model → tool broker → evidence → eval → feedback → outcome |
| **Run Envelope** | Canonical structure of an Aegis-governed run |
| **Run Events** | Event families and required event fields |
| **Run Timeline** | Human-readable view of what happened |
| **Run States** | Created, running, waiting approval, completed, failed, etc. |
| **Trace Identity** | `tenant_id`, `agent_id`, `run_id`, `trace_id` model |
| **Failure Handling** | No silent failure; errors become events |
| **Approval Flow** | Approval request, decision, escalation, denial |
| **Golden Workflow** | Governed Sales/Ops Assistant |
| **Sales/Ops Assistant Demo** | Concrete MVP demo narrative |
| **Workflow Versioning** | How workflows change over time |
| **Autonomy Levels** | Observe-only, draft-only, approval-gated, bounded autonomous, etc. |

---

## 5. Memory Governance Pages

| Page | Purpose |
|---|---|
| **Memory Architecture** | Memory as governed state, not vector dump |
| **Memory Types** | Working, episodic, semantic, procedural, evaluative memory |
| **Memory Record Schema** | Fields required for durable memory |
| **Memory Candidate Schema** | How AI proposes memory |
| **Memory Admission Gate** | Who or what decides memory becomes durable |
| **Memory Retrieval Rules** | Tenant scope, sensitivity, confidence, source |
| **Memory Correction and Supersession** | How wrong memory gets fixed |
| **Memory Expiration** | TTLs, retention, archival |
| **Memory Provenance** | Source, evidence refs, trust chain |
| **Vector Search Policy** | pgvector helps find truth; it is not the truth layer |

---

## 6. Tool Governance Pages

| Page | Purpose |
|---|---|
| **Tool Governance Architecture** | How all tool execution is brokered |
| **Tool Broker** | Responsibilities and decision flow |
| **Tool Manifest Schema** | How tools declare identity, inputs, outputs, risk, permissions |
| **Tool Risk Classes** | Read-only, low-write, medium-write, high-write, critical |
| **Tool Proposal Flow** | Model output → proposal → broker → policy → result |
| **Tool Execution Boundaries** | What tools may and may not do |
| **Tool Result Filtering** | How tool outputs are sanitized before returning to model/user |
| **Synthetic MVP Tools** | `crm.read_contact`, `crm.suggest_update`, `email.create_draft`, `email.send`, etc. |
| **High-Risk Tool Policy** | Why `email.send` is blocked or approval-gated in MVP |
| **MCP Adapter Strategy** | MCP as adapter, not domain core |

---

## 7. Policy and Safety Pages

| Page | Purpose |
|---|---|
| **Policy Architecture** | Policy Enforcement Points and Policy Decision Points |
| **Policy Decision Model** | `allow`, `deny`, `require_approval`, `sanitize`, `redact`, `escalate`, `defer` |
| **Policy Checkpoints** | Gateway, runtime, memory, tool broker, output release, evidence export |
| **Policy-as-Code Strategy** | OPA/Rego first, adapter neutrality preserved |
| **Policy Pack Index** | Available policies and their purpose |
| **Policy Decision Records** | What must be recorded for every decision |
| **Fail-Closed Rules** | High-risk actions fail closed when policy is unavailable |
| **Data Classification** | Public, internal, confidential, sensitive, restricted |
| **Redaction and Sanitization** | How sensitive data is handled |
| **Safety Boundaries** | What Aegis refuses, blocks, or escalates |

---

## 8. Evidence, Audit, and Trust Pages

| Page | Purpose |
|---|---|
| **Evidence Architecture** | Evidence as first-class product feature |
| **Evidence Pack** | What an Evidence Pack contains |
| **Evidence Levels** | Level 0 through Level 5 evidence maturity |
| **Operational Evidence** | MVP target: Evidence Level 2 |
| **Governance Evidence** | Approvals, memory refs, evals, redaction, outcomes |
| **Audit Trail** | How events, decisions, outputs, and approvals connect |
| **Evidence Export Format** | Markdown, JSON, PDF later |
| **Trust Artifacts** | Evidence packs, eval reports, policy decisions, outcome records |
| **Evidence Completeness Rules** | No evidence-free governed run |
| **Evidence Redaction** | How exported evidence avoids leaking sensitive data |

---

## 9. Evaluation and Learning Pages

| Page | Purpose |
|---|---|
| **Evaluation Architecture** | Evals as delivery and promotion gates |
| **Eval Case Schema** | Structure of individual eval cases |
| **Eval Pack Schema** | Grouping evals by workflow, version, or risk |
| **Golden Workflow Evals** | MVP evals for Sales/Ops Assistant |
| **Eval Dimensions** | Task completion, policy compliance, evidence completeness, usefulness, safety |
| **Regression Testing** | How failures become tests |
| **Promotion Gates** | No promotion without proof |
| **Feedback Architecture** | Human feedback as structured data |
| **Feedback Record Schema** | Feedback capture model |
| **Learning Loop** | Feedback → classification → candidate → review → artifact change → evals |
| **Failure Taxonomy** | Hallucination, tool misuse, memory error, policy error, output quality, etc. |

---

## 10. Business Outcome Pages

| Page | Purpose |
|---|---|
| **Outcome Architecture** | How business value is recorded |
| **Business Outcome Record Schema** | Estimated vs verified outcomes |
| **Outcome Metrics** | Time saved, risk prevented, draft created, approval required, eval passed |
| **ROI Evidence** | How Aegis proves or estimates business value |
| **Outcome Dashboards** | Future dashboard requirements |
| **No Business Claim Without Outcome Record** | Enforcement of the Aegis Law |
| **Consulting Delivery Use Case** | How AIC can use Aegis to prove client value |

---

## 11. Data, Schemas, and Contracts

| Page | Purpose |
|---|---|
| **Schema Index** | List of all canonical schemas |
| **Core Entity Model** | Tenants, users, agents, workflows, runs, tools, policies, evidence |
| **Run Schema** | Run envelope and run events |
| **Memory Schema** | Memory records and candidates |
| **Tool Schema** | Tool manifests, proposals, calls, results |
| **Policy Schema** | Policy decisions and policy metadata |
| **Evidence Schema** | Evidence pack structure |
| **Eval Schema** | Eval cases, eval runs, eval results |
| **Feedback Schema** | Feedback records |
| **Outcome Schema** | Business outcome events |
| **API Contract Index** | API endpoints and versioning |
| **Event Contract Index** | Event names, payloads, versions |
| **Database Tables** | Current and planned tables |
| **Migration Rules** | How database changes should be introduced |
| **Versioning Policy** | Schema, API, workflow, policy, prompt, and tool versions |

---

## 12. ADR and Decision Pages

| Page | Purpose |
|---|---|
| **ADR Index** | List of all architecture decision records |
| **Product Decision Records** | Product-level decisions |
| **Technical Decision Records** | Engineering-level decisions |
| **Decision Log** | Chronological project decision history |
| **Open Questions** | Unresolved architectural/product questions |
| **Decision Criteria** | How Aegis decisions should be made |
| **Rejected Alternatives** | Ideas considered and intentionally rejected |

---

## 13. Work Management Pages

| Page | Purpose |
|---|---|
| **Epic Index** | All epics |
| **Work Packet Index** | All work packets |
| **Task Index** | All implementation tasks |
| **Current Sprint or Current Batch** | What is being worked on now |
| **Backlog** | Future work |
| **Roadmap** | MVP-A, MVP-B, v1, v2 |
| **Acceptance Criteria Standards** | What “done” means |
| **Definition of Done** | Project-wide done criteria |
| **Issue Label Taxonomy** | GitHub labels and meanings |
| **Branching and PR Policy** | How changes should flow |
| **Release Plan** | How versions are cut |
| **Changelog** | Human-readable change history |

---

## 14. Developer Setup Pages

| Page | Purpose |
|---|---|
| **Developer Setup** | How to clone and run locally |
| **Environment Variables** | `.env` guide |
| **Local Development** | Doctor script, dev script, services |
| **Repository Structure** | Explanation of folders |
| **Scripts** | What each script does |
| **Testing Guide** | Unit, integration, contract, eval tests |
| **Linting and Formatting** | Code quality rules |
| **Debugging Guide** | Common local errors and fixes |
| **CI Guide** | GitHub Actions and required checks |
| **Dependency Policy** | How dependencies are added or upgraded |
| **Generated Files Policy** | What can be generated and committed |
| **AI Agent Contributor Guide** | Rules for Codex/agents working in the repo |

---

## 15. Security and Governance Pages

| Page | Purpose |
|---|---|
| **Security Overview** | Security posture and assumptions |
| **Threat Model** | Threats specific to agentic AI control planes |
| **Risk Register** | Known risks and mitigations |
| **Control Catalog** | Controls Aegis implements or plans to implement |
| **Tenant Isolation** | No cross-tenant leakage |
| **Identity and Access Model** | Users, tenants, agents, roles |
| **Secrets Management** | Rules for credentials and tool access |
| **Auditability** | What must be recorded and why |
| **Compliance Posture** | What is in scope and out of scope |
| **Data Retention** | Evidence, events, memory, feedback, outcomes |
| **Privacy Rules** | Redaction, sensitive data, memory governance |
| **Abuse Cases** | How Aegis could be misused and how to prevent it |

---

## 16. Operations and Observability Pages

| Page | Purpose |
|---|---|
| **Operations Overview** | How Aegis should be operated |
| **Observability Architecture** | Logs, metrics, traces, evidence |
| **Tracing Model** | Trace propagation through runs |
| **Logging Policy** | Structured logs and sensitive data rules |
| **Metrics** | Reliability, safety, eval, outcome metrics |
| **Health Checks** | Service health expectations |
| **Runbooks** | Operational response guides |
| **Incident Response** | What happens when Aegis fails |
| **Backup and Restore** | Future persistence safety |
| **SLOs** | Service-level objectives later |
| **Cost Tracking** | Model/tool/runtime cost records |

---

## 17. Integration and Adapter Pages

| Page | Purpose |
|---|---|
| **Integration Architecture** | Adapter-first integration model |
| **Model Provider Adapters** | OpenAI, local models, mock provider, future providers |
| **Tool Adapters** | CRM, email, docs, storage, internal tools |
| **Policy Adapter** | OPA/Rego and mock adapter |
| **Memory Adapter** | PostgreSQL, pgvector, future vector stores |
| **Telemetry Adapter** | OpenTelemetry later |
| **MCP Adapter** | Model Context Protocol as integration layer later |
| **SDK Strategy** | TypeScript/Python SDKs later |
| **Webhook Strategy** | Inbound/outbound webhooks later |
| **Connector Registry** | Future connector catalog |

---

## 18. Demo, Examples, and Tutorials

| Page | Purpose |
|---|---|
| **Demo Overview** | What the first demo shows |
| **Sales/Ops Assistant Walkthrough** | Step-by-step golden workflow |
| **Synthetic Data Guide** | Safe fake data for demos |
| **Example Evidence Pack** | Sample evidence output |
| **Example Policy Decision** | Sample allow/deny/approval decision |
| **Example Tool Manifest** | Sample tool declaration |
| **Example Memory Record** | Sample governed memory |
| **Example Eval Case** | Sample eval case |
| **Tutorial: Create a Governed Run** | First developer tutorial |
| **Tutorial: Add a Tool** | Tool manifest and broker flow |
| **Tutorial: Add a Policy** | Policy pack flow |
| **Tutorial: Add an Eval** | Eval case creation |
| **Tutorial: Generate Evidence** | Evidence pack walkthrough |

---

## 19. Contributor and Project Governance Pages

| Page | Purpose |
|---|---|
| **Contributing Guide** | How humans contribute |
| **AI Agent Instructions** | Rules for AI coding agents |
| **Coding Standards** | Language/style standards |
| **Documentation Standards** | How docs should be written |
| **Commit Standards** | Commit message format |
| **PR Review Checklist** | Required review checks |
| **Architecture Review Checklist** | Architecture gate before major changes |
| **Security Review Checklist** | Security gate before risky changes |
| **Release Checklist** | Pre-release checks |
| **Maintainer Guide** | How to steward the project |
| **Governance Model** | How decisions are approved |

---

## 20. Reference Pages

| Page | Purpose |
|---|---|
| **Terminology Reference** | Quick definitions |
| **Command Reference** | CLI/API commands later |
| **Environment Reference** | Config/env vars |
| **Event Type Reference** | `run.*`, `tool.*`, `policy.*`, etc. |
| **Policy Decision Reference** | Decision values and semantics |
| **Risk Class Reference** | Tool/action risk classes |
| **Evidence Level Reference** | Evidence Level 0–5 |
| **Autonomy Level Reference** | Trust/autonomy ladder |
| **Status Reference** | Proposed, accepted, active, deprecated |
| **Error Code Reference** | Future structured errors |

---

# Essential First 20 Wiki Pages

Do not create every page immediately.

Start with these first:

1. **Home**
2. **Start Here**
3. **Product Overview**
4. **Product Charter**
5. **Architecture Overview**
6. **Architecture Doctrine**
7. **Aegis Laws**
8. **System Glossary**
9. **System Planes**
10. **Core Runtime Loop**
11. **Golden Workflow**
12. **MVP Scope**
13. **Run Envelope**
14. **Tool Governance Plane**
15. **Memory Plane**
16. **Policy and Safety Plane**
17. **Evidence Pack**
18. **Evaluation Strategy**
19. **Business Outcome Model**
20. **Work Packet Index**

---

# Suggested Wiki Build Order

## Phase 1 — Navigation and Foundation

1. Home
2. Start Here
3. Wiki Index
4. Product Overview
5. Product Charter
6. Architecture Overview
7. Aegis Laws
8. System Glossary

## Phase 2 — MVP Execution Pages

1. MVP Scope
2. Golden Workflow
3. Core Runtime Loop
4. Run Envelope
5. Tool Governance Plane
6. Policy and Safety Plane
7. Evidence Pack
8. Evaluation Strategy
9. Business Outcome Model

## Phase 3 — Engineering and Governance Pages

1. Developer Setup
2. Repository Structure
3. Work Packet Index
4. ADR Index
5. Schema Index
6. Event Contract Index
7. API Contract Index
8. Testing Guide
9. AI Agent Contributor Guide

## Phase 4 — Trust, Security, and Operations Pages

1. Security Overview
2. Threat Model
3. Risk Register
4. Control Catalog
5. Observability Architecture
6. Incident Response
7. Data Retention
8. Compliance Posture

---

# Recommended Wiki Philosophy

The AIC Aegis wiki should not become a random collection of notes.

It should become the project’s operating manual.

Every page should answer at least one of these questions:

1. What is Aegis?
2. Why does Aegis exist?
3. What must Aegis never violate?
4. How does Aegis govern AI work?
5. What is being built first?
6. How should humans contribute?
7. How should AI agents contribute?
8. What decisions have already been made?
9. What is the source of truth?
10. What proves the system is working?

---

# North Star

Aegis exists to make AI work safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

Every wiki page should support that goal.