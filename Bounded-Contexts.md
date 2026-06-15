Runtime, Memory, Tool Governance, Policy, Evidence, Evaluation, Feedback, Outcome, and Identity contexts.

---

## Purpose

Aegis uses Domain-Driven Design bounded contexts to keep responsibilities clear.

Each bounded context owns its own language, rules, entities, events, and invariants.

The MVP may implement these contexts inside one modular system.

They do not need to become separate services immediately.

---

## Bounded Context Overview

| Context                 | Responsibility                                            |
| ----------------------- | --------------------------------------------------------- |
| Runtime Context         | Run lifecycle, state machine, orchestration               |
| Memory Context          | Memory records, candidates, retrieval, admission          |
| Tool Governance Context | Tool manifests, proposals, broker decisions               |
| Policy Context          | Policy checkpoints, decisions, reasons, versions          |
| Evidence Context        | Evidence Packs, audit trails, exports                     |
| Evaluation Context      | Eval cases, eval runs, eval results                       |
| Feedback Context        | Feedback records and failure classification               |
| Outcome Context         | Business outcomes and value tracking                      |
| Identity/Tenant Context | Tenants, users, agents, roles, isolation                  |
| Integration Context     | External model, tool, storage, policy, telemetry adapters |

---

## Runtime Context

Owns:

* Run,
* Run Envelope,
* Run Event,
* Run State,
* Workflow Execution,
* Runtime Orchestration.

Responsibilities:

* create run,
* start run,
* append events,
* manage state,
* route model outputs,
* coordinate tool proposals,
* complete or fail run.

Does not own:

* actual tool execution internals,
* policy engine internals,
* memory admission logic,
* evidence export internals.

---

## Memory Context

Owns:

* Memory Record,
* Memory Candidate,
* Memory Admission Decision,
* Memory Event,
* Memory Retrieval Rule.

Responsibilities:

* govern retrieval,
* propose memory candidates,
* admit or reject memory,
* correct memory,
* supersede memory,
* expire memory,
* preserve provenance.

Does not own:

* model reasoning,
* business outcome scoring,
* external vector database internals.

---

## Tool Governance Context

Owns:

* Tool Manifest,
* Tool Proposal,
* Tool Broker,
* Tool Call,
* Tool Result,
* Tool Risk Class.

Responsibilities:

* validate tool proposals,
* check manifests,
* classify risk,
* request policy decision,
* require approval when needed,
* execute or deny,
* filter results,
* record tool events.

Does not own:

* policy rule authoring,
* external tool internals,
* model generation.

---

## Policy Context

Owns:

* Policy Decision,
* Policy Checkpoint,
* Policy Reason,
* Policy Version,
* Policy Decision Record.

Responsibilities:

* evaluate sensitive actions,
* return allow/deny/approval/redaction decisions,
* fail closed for high-risk actions,
* record reasons,
* preserve policy metadata.

Does not own:

* tool execution,
* memory persistence,
* evidence rendering.

---

## Evidence Context

Owns:

* Evidence Pack,
* Evidence Summary,
* Evidence Level,
* Evidence Export,
* Evidence Redaction.

Responsibilities:

* generate Evidence Packs,
* link evidence to run events,
* include model/tool/policy refs,
* include approvals,
* include evals and outcomes,
* support review and export.

Does not own:

* policy logic,
* tool execution,
* model output generation.

---

## Evaluation Context

Owns:

* Eval Case,
* Eval Pack,
* Eval Run,
* Eval Result,
* Eval Dimension.

Responsibilities:

* run evals,
* record eval results,
* detect regressions,
* support promotion gates,
* score workflow quality.

Does not own:

* runtime orchestration,
* evidence rendering,
* business outcome estimation.

---

## Feedback Context

Owns:

* Feedback Record,
* Feedback Classification,
* Correction Request,
* Improvement Suggestion.

Responsibilities:

* capture feedback,
* classify failures,
* propose improvements,
* link feedback to runs,
* feed evals and memory candidates.

Does not own:

* automatic self-modification,
* final promotion decisions,
* direct durable memory admission.

---

## Outcome Context

Owns:

* Business Outcome,
* Outcome Record,
* Outcome Type,
* Measurement Type,
* Outcome Confidence.

Responsibilities:

* record estimated outcomes,
* record verified outcomes,
* distinguish estimates from verified value,
* connect outcomes to evidence,
* support value rollups.

Does not own:

* raw model output,
* policy enforcement,
* tool execution.

---

## Identity/Tenant Context

Owns:

* Tenant,
* User,
* Role,
* Permission,
* Agent Identity,
* Tenant Scope.

Responsibilities:

* enforce tenant identity,
* support user and agent attribution,
* prevent cross-tenant leakage,
* support authorization decisions.

Does not own:

* policy rule content,
* external identity provider internals in MVP.

---

## Integration Context

Owns:

* model provider adapters,
* tool adapters,
* storage adapters,
* policy engine adapters,
* telemetry adapters,
* future MCP adapters.

Responsibilities:

* connect Aegis to external systems,
* implement ports,
* isolate infrastructure details,
* preserve domain independence.

Does not own:

* domain rules,
* core entity definitions,
* product doctrine.

---

## Bounded Context Rules

1. Each context owns its language.
2. Domain concepts should not be duplicated casually.
3. Cross-context communication should use explicit application services, commands, queries, or events.
4. Infrastructure adapters should not define the domain.
5. Logical boundaries come before physical service boundaries.

---

## MVP Guidance

In the MVP, bounded contexts may live in one codebase.

Recommended approach:

```text
packages/core/
  runtime/
  memory/
  tools/
  policy/
  evidence/
  evals/
  feedback/
  outcomes/
  identity/
```

Physical separation can come later.

---

## North Star

Bounded contexts exist so Aegis can grow without losing domain clarity.
