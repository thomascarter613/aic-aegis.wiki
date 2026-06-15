Checks that protect architecture quality for **AIC Aegis**.

---

## Purpose

Architecture fitness functions are tests, checks, reviews, or rules that protect the system from architectural drift.

They help ensure Aegis remains:

* governable,
* policy-enforced,
* evidence-backed,
* domain-driven,
* local-first,
* and aligned with the Aegis Laws.

---

## Fitness Function Categories

Aegis fitness functions should cover:

1. domain boundaries,
2. identity and traceability,
3. tool governance,
4. memory governance,
5. policy enforcement,
6. evidence generation,
7. event recording,
8. eval coverage,
9. outcome tracking,
10. tenant isolation,
11. local development,
12. dependency control.

---

## Domain Boundary Fitness

| Fitness Function                                 | Requirement                                                  |
| ------------------------------------------------ | ------------------------------------------------------------ |
| Domain core has no provider SDK imports          | Domain must not import model provider SDKs                   |
| Domain core has no database client imports       | Domain must not import Postgres, Redis, ORM, or driver types |
| Domain core has no cloud SDK imports             | Cloud SDKs belong in adapters                                |
| Domain core has no UI framework imports          | UI must depend inward                                        |
| Domain core uses ports for external capabilities | Infrastructure implements ports                              |

---

## Identity Fitness

| Fitness Function                  | Requirement                                       |
| --------------------------------- | ------------------------------------------------- |
| Governed runs require `tenant_id` | Every run is tenant-scoped                        |
| Governed runs require `agent_id`  | Every run identifies the agent or workflow        |
| Governed runs require `run_id`    | Every run has a stable run identifier             |
| Governed runs require `trace_id`  | Every run can be traced                           |
| Events include identity           | Important events include relevant identity fields |

---

## Tool Governance Fitness

| Fitness Function                  | Requirement                                    |
| --------------------------------- | ---------------------------------------------- |
| Tool calls go through Tool Broker | No direct model-to-tool execution              |
| Tools require manifests           | No unmanifested tools                          |
| Tool proposals are recorded       | Proposed tool use is visible                   |
| Tool risk class is required       | Every tool has a risk classification           |
| High-risk tools fail closed       | Risky tools require approval or denial         |
| Tool results are filtered         | Results are sanitized before reuse when needed |

---

## Memory Governance Fitness

| Fitness Function                  | Requirement                                 |
| --------------------------------- | ------------------------------------------- |
| Durable memory requires admission | Model cannot write trusted memory directly  |
| Memory is tenant-scoped           | No cross-tenant memory leakage              |
| Memory has source/provenance      | Memory must explain where it came from      |
| Memory has confidence             | Confidence is explicit                      |
| Memory has lifecycle status       | Active, rejected, superseded, expired, etc. |
| Memory correction is possible     | Incorrect memory can be fixed or superseded |

---

## Policy Fitness

| Fitness Function                              | Requirement                                   |
| --------------------------------------------- | --------------------------------------------- |
| Sensitive actions require policy              | Runtime policy checks are required            |
| Policy decisions are recorded                 | Decisions include reason and policy reference |
| Policy supports deny                          | Not every action can proceed                  |
| Policy supports approval gates                | Risky actions can pause                       |
| Policy unavailable fails closed for high risk | Unsafe default is deny/hold                   |
| Policy is adapter-based                       | Domain does not depend on OPA internals       |

---

## Evidence Fitness

| Fitness Function                          | Requirement                                         |
| ----------------------------------------- | --------------------------------------------------- |
| Completed governed runs generate evidence | Evidence Pack or incomplete-evidence event required |
| Evidence includes run identity            | Evidence links to tenant, agent, run, trace         |
| Evidence includes policy decisions        | Policy decisions are reviewable                     |
| Evidence includes tool decisions          | Tool proposals and results are reviewable           |
| Evidence includes output refs             | Outputs are attributable                            |
| Evidence incompleteness is recorded       | Missing evidence must be visible                    |

---

## Event Fitness

| Fitness Function                    | Requirement                        |
| ----------------------------------- | ---------------------------------- |
| Important state changes emit events | Run lifecycle changes are recorded |
| Known failures emit events          | No silent failure                  |
| Tool proposals emit events          | Tool proposal path is visible      |
| Policy decisions emit events        | Policy path is visible             |
| Evidence generation emits events    | Evidence path is visible           |
| Outcome recording emits events      | Outcome path is visible            |

---

## Eval Fitness

| Fitness Function                | Requirement                                            |
| ------------------------------- | ------------------------------------------------------ |
| Golden workflow has evals       | MVP workflow has at least basic eval                   |
| Eval results are recorded       | Eval outcomes are attached to run/workflow             |
| Failed evals are visible        | Regression should not be hidden                        |
| Promotion uses eval gates later | No promotion without proof                             |
| Eval dimensions are explicit    | Safety, usefulness, evidence, policy, tool correctness |

---

## Outcome Fitness

| Fitness Function                           | Requirement                           |
| ------------------------------------------ | ------------------------------------- |
| Business value claims require records      | No value claim without outcome record |
| Outcomes distinguish estimated vs verified | Honest measurement                    |
| Outcomes link to runs                      | Value is attributable                 |
| Outcomes link to evidence                  | Value is reviewable                   |
| Risk prevention can be recorded            | Prevented harm counts as value        |

---

## Tenant Isolation Fitness

| Fitness Function                         | Requirement                         |
| ---------------------------------------- | ----------------------------------- |
| Tenant-owned records require `tenant_id` | No unscoped tenant data             |
| Queries are tenant-scoped                | Reads must not leak data            |
| Memory is tenant-scoped                  | No cross-tenant memory retrieval    |
| Evidence is tenant-scoped                | Evidence exports are isolated       |
| Tool permissions are tenant-aware        | Tool authorization considers tenant |

---

## Local-First Fitness

| Fitness Function              | Requirement                         |
| ----------------------------- | ----------------------------------- |
| Project can run locally       | MVP does not require cloud          |
| Synthetic demo data exists    | Demo avoids sensitive data          |
| Mock model provider exists    | Demo can run deterministically      |
| Mock or synthetic tools exist | Tool governance can be shown safely |
| Developer setup is documented | Contributors can reproduce locally  |

---

## Dependency Fitness

| Fitness Function                             | Requirement                                    |
| -------------------------------------------- | ---------------------------------------------- |
| Dependencies are justified                   | No random dependency sprawl                    |
| Provider dependencies are isolated           | Provider-specific code belongs in adapters     |
| Security-sensitive dependencies are reviewed | Tool/policy/security dependencies require care |
| Generated files are controlled               | Generated artifacts must be reproducible       |

---

## MVP Fitness Checklist

MVP-A should pass these checks:

1. Can create a governed run.
2. Run has `tenant_id`, `agent_id`, `run_id`, `trace_id`.
3. Run events are recorded.
4. Mock model can propose a tool call.
5. Tool call goes through Tool Broker.
6. Policy returns allow, deny, or require approval.
7. High-risk action is denied or approval-gated.
8. Evidence Pack is generated.
9. Run timeline is viewable.
10. Failures become events.

---

## North Star

Fitness functions exist to protect the Aegis mission:

> Make AI work safe enough, observable enough, correctable enough, auditable enough, and measurable enough to operate inside real businesses.
