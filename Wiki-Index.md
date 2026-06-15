Complete index for the **AIC Aegis** GitHub Wiki.

AIC Aegis is the **AIC AI Reliability Control Plane**: a governed runtime layer for making AI systems safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

Use this page as the main table of contents for the wiki.

---

## Core Navigation

| Page | Purpose |
|---|---|
| [[Home]] | Main project landing page |
| [[Start Here]] | Recommended reading path for new contributors, AI agents, and future maintainers |
| [[Wiki Index]] | Complete wiki table of contents |
| [[Project Status]] | Current phase, active work, blockers, roadmap, and completion status |
| [[Glossary]] | Canonical project terminology |
| [[FAQs]] | Frequently asked questions |

---

## Product Foundation

| Page | Purpose |
|---|---|
| [[Product Overview]] | What Aegis is, what it is not, and why it exists |
| [[Product Charter]] | Canonical product charter for Aegis |
| [[Mission and Vision]] | Long-term purpose and destination |
| [[Strategic Thesis]] | Why operational trust is the bottleneck in business AI adoption |
| [[Product Category]] | Definition of the AI Reliability Control Plane category |
| [[Target Users]] | Initial and future users |
| [[Buyer Personas]] | Founder/operator, CTO, SMB ops leader, AI consultant, and future personas |
| [[Primary Use Cases]] | Jobs Aegis should support |
| [[Non-Goals]] | What Aegis should not become |
| [[MVP Scope]] | What is included and excluded from the MVP |
| [[Product Principles]] | Product-level rules and operating principles |
| [[Success Metrics]] | How Aegis will know it is working |
| [[Business Outcome Model]] | How Aegis connects AI work to measurable value |

---

## Architecture Foundation

| Page | Purpose |
|---|---|
| [[Architecture Overview]] | High-level system architecture |
| [[Architecture Doctrine]] | Clean Architecture, DDD, event-rich, policy-enforced doctrine |
| [[Aegis Laws]] | Constitutional rules of the system |
| [[Architecture Fitness Functions]] | Checks that protect architecture quality |
| [[System Context]] | Where Aegis sits between users, agents, models, tools, policy, memory, and business systems |
| [[System Planes]] | Overview of the seven Aegis planes |
| [[Bounded Contexts]] | Runtime, Memory, Tool Governance, Policy, Evidence, Evaluation, Feedback, Outcome, Identity |
| [[Clean Architecture Layers]] | Domain core, application layer, adapters, and external interfaces |
| [[Ports and Adapters]] | Boundary design and dependency rules |
| [[Selective CQRS]] | Command/query separation where useful |
| [[Event Architecture]] | Run events, domain events, outbox, and projections |
| [[Data Architecture]] | PostgreSQL, pgvector, data ownership, and persistence strategy |
| [[Deployment Architecture]] | Local-first MVP and future cloud-native path |
| [[Modular Monolith First]] | Why Aegis should not start as many microservices |
| [[Cloud Native v1 Path]] | How Aegis can evolve toward cloud-native deployment |

---

## Core Planes

| Page | Purpose |
|---|---|
| [[Agent Runtime Plane]] | Run lifecycle, orchestration, state transitions, and model call coordination |
| [[Memory Plane]] | Governed memory, retrieval, candidates, admission, correction, and supersession |
| [[Tool Governance Plane]] | Tool registry, manifests, broker, approvals, and risk classes |
| [[Policy and Safety Plane]] | Runtime policy decisions, safety checks, redaction, and fail-closed rules |
| [[Evaluation Plane]] | Eval cases, eval packs, eval runs, results, and promotion gates |
| [[Evidence and Audit Plane]] | Evidence packs, audit trails, trust artifacts, and evidence export |
| [[Learning and Business Outcome Plane]] | Feedback, learning loops, outcome records, and measurable value |

---

## Runtime and Workflow

| Page | Purpose |
|---|---|
| [[Core Runtime Loop]] | Request → run → policy → model → tool broker → evidence → eval → feedback → outcome |
| [[Run Envelope]] | Canonical structure of an Aegis-governed run |
| [[Run Events]] | Event families and required event fields |
| [[Run Timeline]] | Human-readable view of what happened during a run |
| [[Run States]] | Created, running, waiting approval, blocked, completed, failed, cancelled |
| [[Trace Identity]] | `tenant_id`, `agent_id`, `run_id`, and `trace_id` model |
| [[Failure Handling]] | No silent failure; errors become events |
| [[Approval Flow]] | Approval request, decision, escalation, denial, and evidence |
| [[Golden Workflow]] | Governed Sales/Ops Assistant |
| [[Sales Ops Assistant Demo]] | Concrete MVP demo narrative |
| [[Workflow Versioning]] | How workflows change over time |
| [[Autonomy Levels]] | Observe-only, draft-only, approval-gated, bounded autonomous, and future trust levels |

---

## Memory Governance

| Page | Purpose |
|---|---|
| [[Memory Architecture]] | Memory as governed state, not a vector dump |
| [[Memory Types]] | Working, episodic, semantic, procedural, and evaluative memory |
| [[Memory Record Schema]] | Required fields for admitted durable memory |
| [[Memory Candidate Schema]] | How AI proposes memory |
| [[Memory Admission Gate]] | Who or what decides memory becomes durable |
| [[Memory Retrieval Rules]] | Tenant scope, sensitivity, confidence, source, and policy |
| [[Memory Correction and Supersession]] | How incorrect memory gets fixed or replaced |
| [[Memory Expiration]] | TTLs, lifecycle rules, archival, and deletion |
| [[Memory Provenance]] | Source, evidence references, confidence, and trust chain |
| [[Vector Search Policy]] | pgvector helps find truth; it is not the truth layer |

---

## Tool Governance

| Page | Purpose |
|---|---|
| [[Tool Governance Architecture]] | How all tool execution is brokered |
| [[Tool Broker]] | Responsibilities and decision flow |
| [[Tool Manifest Schema]] | How tools declare identity, purpose, inputs, outputs, risk, and permissions |
| [[Tool Risk Classes]] | `read_only`, `low_write`, `medium_write`, `high_write`, `critical` |
| [[Tool Proposal Flow]] | Model output → proposal → broker → policy → approval/execution/denial |
| [[Tool Execution Boundaries]] | What tools may and may not do |
| [[Tool Result Filtering]] | How tool outputs are sanitized before returning to the model or user |
| [[Synthetic MVP Tools]] | MVP tools such as `crm.read_contact`, `crm.suggest_update`, `email.create_draft`, and `email.send` |
| [[High Risk Tool Policy]] | Why risky tools such as `email.send` must be blocked or approval-gated |
| [[MCP Adapter Strategy]] | MCP as an adapter, not the domain core |

---

## Policy and Safety

| Page | Purpose |
|---|---|
| [[Policy Architecture]] | Policy Enforcement Points and Policy Decision Points |
| [[Policy Decision Model]] | `allow`, `deny`, `require_approval`, `sanitize`, `redact`, `escalate`, `defer` |
| [[Policy Checkpoints]] | Gateway, runtime, memory, tool broker, output release, and evidence export |
| [[Policy as Code Strategy]] | OPA/Rego first, adapter neutrality preserved |
| [[Policy Pack Index]] | Available and planned policy packs |
| [[Policy Decision Records]] | What must be recorded for every policy decision |
| [[Fail Closed Rules]] | High-risk actions fail closed when policy is unavailable |
| [[Data Classification]] | Public, internal, confidential, sensitive, restricted |
| [[Redaction and Sanitization]] | How sensitive data is handled |
| [[Safety Boundaries]] | What Aegis refuses, blocks, or escalates |

---

## Evidence, Audit, and Trust

| Page | Purpose |
|---|---|
| [[Evidence Architecture]] | Evidence as a first-class product feature |
| [[Evidence Pack]] | What an Evidence Pack contains |
| [[Evidence Levels]] | Evidence Level 0 through Level 5 |
| [[Operational Evidence]] | MVP target: Evidence Level 2 |
| [[Governance Evidence]] | Approvals, memory refs, evals, redaction, and outcomes |
| [[Audit Trail]] | How events, decisions, outputs, approvals, and outcomes connect |
| [[Evidence Export Format]] | Markdown, JSON, PDF, signed archive, and future formats |
| [[Trust Artifacts]] | Evidence packs, eval reports, policy decisions, approval records, and outcome records |
| [[Evidence Completeness Rules]] | No evidence-free governed run |
| [[Evidence Redaction]] | How evidence exports avoid leaking sensitive data |

---

## Evaluation and Learning

| Page | Purpose |
|---|---|
| [[Evaluation Architecture]] | Evals as delivery and promotion gates |
| [[Eval Case Schema]] | Structure of individual eval cases |
| [[Eval Pack Schema]] | Grouping evals by workflow, version, feature, or risk |
| [[Golden Workflow Evals]] | MVP evals for the Sales/Ops Assistant |
| [[Eval Dimensions]] | Task completion, policy compliance, evidence completeness, usefulness, safety |
| [[Regression Testing]] | How failures become tests |
| [[Promotion Gates]] | No promotion without proof |
| [[Feedback Architecture]] | Human feedback as structured data |
| [[Feedback Record Schema]] | Feedback capture model |
| [[Learning Loop]] | Feedback → classification → candidate → review → artifact change → evals |
| [[Failure Taxonomy]] | Hallucination, tool misuse, memory error, policy error, output quality, and more |

---

## Business Outcomes

| Page | Purpose |
|---|---|
| [[Outcome Architecture]] | How business value is recorded |
| [[Business Outcome Record Schema]] | Estimated vs verified outcomes |
| [[Outcome Metrics]] | Time saved, risk prevented, draft created, approval required, eval passed |
| [[ROI Evidence]] | How Aegis proves or estimates business value |
| [[Outcome Dashboards]] | Future dashboard requirements |
| [[No Business Claim Without Outcome Record]] | Enforcement of the Aegis Law |
| [[Consulting Delivery Use Case]] | How AIC can use Aegis to prove client value |

---

## Data, Schemas, and Contracts

| Page | Purpose |
|---|---|
| [[Schema Index]] | List of canonical schemas |
| [[Core Entity Model]] | Tenants, users, agents, workflows, runs, tools, policies, evidence |
| [[Run Schema]] | Run envelope and run events |
| [[Memory Schema]] | Memory records and memory candidates |
| [[Tool Schema]] | Tool manifests, proposals, calls, and results |
| [[Policy Schema]] | Policy decisions and policy metadata |
| [[Evidence Schema]] | Evidence Pack structure |
| [[Eval Schema]] | Eval cases, eval packs, eval runs, eval results |
| [[Feedback Schema]] | Feedback records |
| [[Outcome Schema]] | Business outcome events |
| [[API Contract Index]] | API endpoints and versioning |
| [[Event Contract Index]] | Event names, payloads, and versions |
| [[Database Tables]] | Current and planned database tables |
| [[Migration Rules]] | How database changes should be introduced |
| [[Versioning Policy]] | Schema, API, workflow, policy, prompt, and tool versions |

---

## ADRs and Decisions

| Page | Purpose |
|---|---|
| [[ADR Index]] | List of architecture decision records |
| [[Product Decision Records]] | Product-level decisions |
| [[Technical Decision Records]] | Engineering-level decisions |
| [[Decision Log]] | Chronological project decision history |
| [[Open Questions]] | Unresolved product and architecture questions |
| [[Decision Criteria]] | How Aegis decisions should be made |
| [[Rejected Alternatives]] | Ideas considered and intentionally rejected |

---

## Work Management

| Page | Purpose |
|---|---|
| [[Epic Index]] | All epics |
| [[Work Packet Index]] | All work packets |
| [[Task Index]] | All implementation tasks |
| [[Current Sprint or Current Batch]] | What is being worked on now |
| [[Backlog]] | Future work |
| [[Roadmap]] | MVP-A, MVP-B, v1, and v2 |
| [[Acceptance Criteria Standards]] | What “done” means at task/work-packet level |
| [[Definition of Done]] | Project-wide completion criteria |
| [[Issue Label Taxonomy]] | GitHub labels and meanings |
| [[Branching and PR Policy]] | How changes should flow |
| [[Release Plan]] | How versions are cut |
| [[Changelog]] | Human-readable change history |

---

## Developer Setup

| Page | Purpose |
|---|---|
| [[Developer Setup]] | How to clone and run locally |
| [[Environment Variables]] | `.env` guide |
| [[Local Development]] | Doctor script, dev script, local services |
| [[Repository Structure]] | Explanation of folders and ownership |
| [[Scripts]] | What each script does |
| [[Testing Guide]] | Unit, integration, contract, eval, and acceptance tests |
| [[Linting and Formatting]] | Code quality rules |
| [[Debugging Guide]] | Common local errors and fixes |
| [[CI Guide]] | GitHub Actions and required checks |
| [[Dependency Policy]] | How dependencies are added or upgraded |
| [[Generated Files Policy]] | What can be generated and committed |
| [[AI Agent Contributor Guide]] | Rules for Codex and other AI agents working in the repo |

---

## Security and Governance

| Page | Purpose |
|---|---|
| [[Security Overview]] | Security posture and assumptions |
| [[Threat Model]] | Threats specific to agentic AI control planes |
| [[Risk Register]] | Known risks and mitigations |
| [[Control Catalog]] | Controls Aegis implements or plans to implement |
| [[Tenant Isolation]] | No cross-tenant leakage |
| [[Identity and Access Model]] | Users, tenants, agents, roles, permissions |
| [[Secrets Management]] | Rules for credentials and tool access |
| [[Auditability]] | What must be recorded and why |
| [[Compliance Posture]] | What is in scope and out of scope |
| [[Data Retention]] | Evidence, events, memory, feedback, and outcomes |
| [[Privacy Rules]] | Redaction, sensitive data, and memory governance |
| [[Abuse Cases]] | How Aegis could be misused and how to prevent it |

---

## Operations and Observability

| Page | Purpose |
|---|---|
| [[Operations Overview]] | How Aegis should be operated |
| [[Observability Architecture]] | Logs, metrics, traces, evidence, and events |
| [[Tracing Model]] | Trace propagation through runs |
| [[Logging Policy]] | Structured logs and sensitive data rules |
| [[Metrics]] | Reliability, safety, eval, cost, and outcome metrics |
| [[Health Checks]] | Service health expectations |
| [[Runbooks]] | Operational response guides |
| [[Incident Response]] | What happens when Aegis fails |
| [[Backup and Restore]] | Future persistence safety |
| [[SLOs]] | Service-level objectives later |
| [[Cost Tracking]] | Model, tool, runtime, and infrastructure cost records |

---

## Integrations and Adapters

| Page | Purpose |
|---|---|
| [[Integration Architecture]] | Adapter-first integration model |
| [[Model Provider Adapters]] | OpenAI, local models, mock provider, and future providers |
| [[Tool Adapters]] | CRM, email, docs, storage, internal tools |
| [[Policy Adapter]] | OPA/Rego and mock policy adapters |
| [[Memory Adapter]] | PostgreSQL, pgvector, and future vector stores |
| [[Telemetry Adapter]] | OpenTelemetry later |
| [[MCP Adapter]] | Model Context Protocol as an integration layer later |
| [[SDK Strategy]] | TypeScript and Python SDKs later |
| [[Webhook Strategy]] | Inbound and outbound webhooks later |
| [[Connector Registry]] | Future connector catalog |

---

## Demos, Examples, and Tutorials

| Page | Purpose |
|---|---|
| [[Demo Overview]] | What the first demo shows |
| [[Sales Ops Assistant Walkthrough]] | Step-by-step golden workflow walkthrough |
| [[Synthetic Data Guide]] | Safe fake data for demos and tests |
| [[Example Evidence Pack]] | Sample evidence output |
| [[Example Policy Decision]] | Sample allow, deny, or approval-gated decision |
| [[Example Tool Manifest]] | Sample tool declaration |
| [[Example Memory Record]] | Sample governed memory |
| [[Example Eval Case]] | Sample eval case |
| [[Tutorial Create a Governed Run]] | First developer tutorial |
| [[Tutorial Add a Tool]] | Tool manifest and broker flow |
| [[Tutorial Add a Policy]] | Policy pack flow |
| [[Tutorial Add an Eval]] | Eval case creation |
| [[Tutorial Generate Evidence]] | Evidence Pack walkthrough |

---

## Contributor and Project Governance

| Page | Purpose |
|---|---|
| [[Contributing Guide]] | How humans contribute |
| [[AI Agent Instructions]] | Rules for AI coding agents |
| [[Coding Standards]] | Language and style standards |
| [[Documentation Standards]] | How docs should be written |
| [[Commit Standards]] | Commit message format |
| [[PR Review Checklist]] | Required review checks |
| [[Architecture Review Checklist]] | Architecture gate before major changes |
| [[Security Review Checklist]] | Security gate before risky changes |
| [[Release Checklist]] | Pre-release checks |
| [[Maintainer Guide]] | How to steward the project |
| [[Governance Model]] | How decisions are approved |

---

## Reference

| Page | Purpose |
|---|---|
| [[Terminology Reference]] | Quick definitions |
| [[Command Reference]] | CLI/API commands later |
| [[Environment Reference]] | Config and environment variables |
| [[Event Type Reference]] | `run.*`, `tool.*`, `policy.*`, `memory.*`, `evidence.*`, etc. |
| [[Policy Decision Reference]] | Decision values and semantics |
| [[Risk Class Reference]] | Tool and action risk classes |
| [[Evidence Level Reference]] | Evidence Level 0 through Level 5 |
| [[Autonomy Level Reference]] | Trust and autonomy ladder |
| [[Status Reference]] | Proposed, accepted, active, deprecated, rejected |
| [[Error Code Reference]] | Future structured errors |

---

# Essential First 20 Pages

Create these pages first.

1. [[Home]]
2. [[Start Here]]
3. [[Wiki Index]]
4. [[Project Status]]
5. [[FAQs]]
6. [[Glossary]]
7. [[Product Overview]]
8. [[Product Charter]]
9. [[Architecture Overview]]
10. [[Architecture Doctrine]]
11. [[Aegis Laws]]
12. [[System Planes]]
13. [[Core Runtime Loop]]
14. [[Golden Workflow]]
15. [[MVP Scope]]
16. [[Run Envelope]]
17. [[Tool Governance Plane]]
18. [[Policy and Safety Plane]]
19. [[Evidence Pack]]
20. [[Work Packet Index]]

---

# Suggested Build Order

## Phase 1 — Navigation and Foundation

1. [[Home]]
2. [[Start Here]]
3. [[Wiki Index]]
4. [[Project Status]]
5. [[FAQs]]
6. [[Glossary]]

## Phase 2 — Product and Architecture

1. [[Product Overview]]
2. [[Product Charter]]
3. [[Mission and Vision]]
4. [[Strategic Thesis]]
5. [[Architecture Overview]]
6. [[Architecture Doctrine]]
7. [[Aegis Laws]]
8. [[System Planes]]

## Phase 3 — MVP Execution

1. [[MVP Scope]]
2. [[Golden Workflow]]
3. [[Core Runtime Loop]]
4. [[Run Envelope]]
5. [[Run Events]]
6. [[Tool Governance Plane]]
7. [[Policy and Safety Plane]]
8. [[Evidence Pack]]
9. [[Evaluation Strategy]]
10. [[Business Outcome Model]]

## Phase 4 — Work Management and Engineering

1. [[Work Packet Index]]
2. [[ADR Index]]
3. [[Schema Index]]
4. [[Event Contract Index]]
5. [[API Contract Index]]
6. [[Developer Setup]]
7. [[Repository Structure]]
8. [[Testing Guide]]
9. [[AI Agent Contributor Guide]]
10. [[Definition of Done]]

## Phase 5 — Trust, Security, and Operations

1. [[Security Overview]]
2. [[Threat Model]]
3. [[Risk Register]]
4. [[Control Catalog]]
5. [[Tenant Isolation]]
6. [[Observability Architecture]]
7. [[Incident Response]]
8. [[Data Retention]]
9. [[Compliance Posture]]

---

# Wiki Maintenance Rules

Use these rules to keep the wiki useful.

1. Every page should explain one clear topic.
2. Every page should support the Aegis north star.
3. The repository remains the canonical source of truth.
4. The wiki is the human-readable navigation and explanation layer.
5. Architecture changes should be captured in ADRs.
6. Product changes should be captured in product decision records.
7. Implementation work should be captured in work packets and issues.
8. Avoid creating empty pages without purpose.
9. Prefer clear status labels: proposed, accepted, planned, in progress, implemented, verified, deferred, rejected, deprecated.
10. Update this index when pages are added, renamed, merged, or retired.

---

# North Star

Aegis exists to make AI work safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.

The wiki should make that mission easier to understand, build, verify, and preserve.