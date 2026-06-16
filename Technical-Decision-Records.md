<html><head></head><body><h1>Technical Decision Records</h1><p>AIC Aegis uses Technical Decision Records, also called TDRs, to preserve important engineering, architecture, governance, product, security, and implementation decisions over time.</p><p>A TDR is not just a note. It is a durable decision artifact that explains what was decided, why it was decided, what alternatives were considered, what trade-offs were accepted, and how future contributors should evaluate whether the decision still holds.</p><p>Aegis is intended to become an AI Reliability Control Plane. That means its decisions must be explainable, reviewable, auditable, and safe for both humans and AI agents to act on. TDRs are one of the core mechanisms that make that possible.</p><hr><h2>Purpose</h2><p>The purpose of Technical Decision Records is to make Aegis understandable across time.</p><p>Every serious system accumulates decisions. Some are intentional. Some are accidental. Some are temporary compromises that later become invisible permanent architecture.</p><p>Aegis should avoid invisible architecture.</p><p>TDRs exist to make key decisions explicit.</p><p>They help us answer:</p><ul><li><p>What did we decide?</p></li><li><p>Why did we decide it?</p></li><li><p>What alternatives did we reject?</p></li><li><p>What risks did we knowingly accept?</p></li><li><p>What assumptions must remain true for this decision to stay valid?</p></li><li><p>What evidence would cause us to revisit this decision?</p></li><li><p>What work packets, docs, code, tests, policies, and controls are affected?</p></li><li><p>Can an AI agent safely use this decision as project context?</p></li></ul><hr><h2>Decision Record Scope</h2><p>A TDR should be created when a decision has lasting consequences for the product, architecture, operations, governance, security, or development model.</p><p>A TDR is required for decisions involving:</p><ul><li><p>Core architecture</p></li><li><p>Domain boundaries</p></li><li><p>Clean Architecture enforcement</p></li><li><p>Ports and adapters</p></li><li><p>Event design</p></li><li><p>CQRS usage</p></li><li><p>Evidence and auditability</p></li><li><p>Policy enforcement</p></li><li><p>Evaluation strategy</p></li><li><p>Tool execution strategy</p></li><li><p>Memory and context strategy</p></li><li><p>Data persistence</p></li><li><p>API contracts</p></li><li><p>Security controls</p></li><li><p>Risk controls</p></li><li><p>Deployment model</p></li><li><p>Multi-tenancy</p></li><li><p>Local-first versus cloud-first trade-offs</p></li><li><p>Governance workflow</p></li><li><p>AI agent workflow</p></li><li><p>Repository structure</p></li><li><p>Work packet structure</p></li><li><p>Release criteria</p></li><li><p>MVP scope changes</p></li><li><p>Any major deviation from the Aegis Laws or Architecture Doctrine</p></li></ul><p>A TDR is optional for minor implementation details, temporary naming choices, small refactors, or code-level changes that do not alter the system model.</p><hr><h2>Relationship to ADRs</h2><p>Aegis may use both Architecture Decision Records and Technical Decision Records.</p><p>An ADR is a specialized type of decision record focused primarily on architecture.</p><p>A TDR is broader. It may include architecture decisions, but it may also cover product, governance, operational, reliability, evaluation, security, tooling, or execution decisions.</p><p>In Aegis:</p><ul><li><p>ADRs may be used for formal architecture decisions.</p></li><li><p>TDRs may be used for any durable technical or product-technical decision.</p></li><li><p>A TDR can reference one or more ADRs.</p></li><li><p>An ADR can be promoted into or summarized by a TDR if the decision has broader system consequences.</p></li></ul><p>For the MVP phase, TDRs are the default decision format unless a narrower ADR is clearly more appropriate.</p><hr><h2>Decision Record Location</h2><p>Canonical TDRs should live in the main repository, not only in the GitHub wiki.</p><p>Recommended location:</p><pre><code class="language-text">docs/decisions/technical-decisions/
</code></pre><p>Suggested structure:</p><pre><code class="language-text">docs/decisions/technical-decisions/
  README.md
  TDR-0001-use-clean-architecture.md
  TDR-0002-local-first-mvp.md
  TDR-0003-evidence-first-audit-model.md
  TDR-0004-selective-cqrs.md
  TDR-0005-policy-enforced-execution.md
</code></pre><p>The GitHub wiki page should be treated as a readable index and guide. The repository remains the source of truth.</p><hr><h2>Naming Convention</h2><p>TDR files should use the following format:</p><pre><code class="language-text">TDR-0000-short-kebab-case-title.md
</code></pre><p>Examples:</p><pre><code class="language-text">TDR-0001-use-clean-architecture.md
TDR-0002-adopt-local-first-mvp.md
TDR-0003-use-evidence-ledger-for-auditability.md
TDR-0004-use-selective-cqrs-only-where-needed.md
TDR-0005-treat-policy-as-a-first-class-boundary.md
</code></pre><p>TDR numbers are assigned sequentially and should never be reused.</p><p>If a decision is superseded, the original TDR stays in place and its status changes to <code inline="">Superseded</code>.</p><hr><h2>TDR Status Values</h2><p>Each TDR must have exactly one status.</p><p>Allowed statuses:</p>
Status | Meaning
-- | --
Proposed | The decision is being considered but is not yet accepted.
Accepted | The decision is active and should guide implementation.
Implemented | The decision is accepted and has been materially implemented.
Superseded | A newer TDR replaces this decision.
Deprecated | The decision is no longer recommended but may still exist in the system.
Rejected | The decision was considered and intentionally not adopted.
Deferred | The decision is important but intentionally postponed.

<p>Most MVP decisions should start as <code inline="">Accepted</code> only when they are specific enough to guide implementation.</p><hr><h2>Required TDR Metadata</h2><p>Each TDR should begin with metadata.</p><p>Template:</p><pre><code class="language-markdown"># TDR-0000: Decision Title

Status: Proposed  
Date: YYYY-MM-DD  
Decision Owner: Thomas Carter / AIC  
Related Work Packets: WP-...  
Related Docs: docs/...  
Related Controls: control IDs or N/A  
Supersedes: TDR-... or N/A  
Superseded By: TDR-... or N/A  
</code></pre><p>The metadata block must be easy for humans and AI agents to parse.</p><hr><h2>Required TDR Sections</h2><p>Each TDR should include the following sections.</p><pre><code class="language-markdown">## Context

Explain the situation, problem, pressure, or opportunity that caused this decision to be needed.

## Decision

State the decision clearly.

## Rationale

Explain why this decision was made.

## Alternatives Considered

List serious alternatives and why they were not chosen.

## Consequences

Describe positive, negative, and neutral consequences.

## Risks

List risks introduced or left unresolved by the decision.

## Mitigations

Explain how risks will be reduced, monitored, or accepted.

## Implementation Notes

Describe how the decision should be implemented.

## Acceptance Criteria

Define how we know the decision has been properly applied.

## Reversal Criteria

Define what evidence would cause us to revisit or reverse the decision.

## AI Agent Guidance

Explain how AI agents should interpret and apply this decision.
</code></pre><hr><h2>TDR Template</h2><p>Use this template when creating a new TDR.</p><pre><code class="language-markdown"># TDR-0000: Title

Status: Proposed  
Date: YYYY-MM-DD  
Decision Owner: Thomas Carter / AIC  
Related Work Packets: N/A  
Related Docs: N/A  
Related Controls: N/A  
Supersedes: N/A  
Superseded By: N/A  

---

## Context

Describe the problem, pressure, constraint, or opportunity that requires a durable decision.

Explain why the decision matters for AIC Aegis.

Include any relevant assumptions.

---

## Decision

State the decision directly.

Use clear language.

Avoid vague phrasing.

---

## Rationale

Explain why this decision is preferred.

Connect the decision to Aegis doctrine, including:

- Clean Architecture
- Domain-driven design
- Event-rich design
- Selective CQRS
- Policy enforcement
- Evidence-first auditability
- Local-first MVP
- Cloud-native-capable evolution
- AI-agent-safe execution

---

## Alternatives Considered

### Alternative 1: Name

Explain the alternative.

Reason rejected:

- Reason 1
- Reason 2

### Alternative 2: Name

Explain the alternative.

Reason rejected:

- Reason 1
- Reason 2

---

## Consequences

### Positive Consequences

- Positive consequence 1
- Positive consequence 2

### Negative Consequences

- Negative consequence 1
- Negative consequence 2

### Neutral Consequences

- Neutral consequence 1
- Neutral consequence 2

---

## Risks

| Risk | Impact | Likelihood | Notes |
|---|---:|---:|---|
| Risk 1 | High | Medium | Notes |
| Risk 2 | Medium | Low | Notes |

---

## Mitigations

- Mitigation 1
- Mitigation 2
- Mitigation 3

---

## Implementation Notes

Implementation should follow these rules:

- Rule 1
- Rule 2
- Rule 3

Affected areas:

- `docs/...`
- `src/...`
- `tests/...`
- `policies/...`

---

## Acceptance Criteria

This decision is properly applied when:

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3
- [ ] Relevant tests exist.
- [ ] Relevant documentation exists.
- [ ] Relevant work packets reference this decision.
- [ ] AI agents can safely use this decision as context.

---

## Reversal Criteria

Revisit this decision if:

- Condition 1
- Condition 2
- Condition 3

---

## AI Agent Guidance

AI agents working on AIC Aegis must treat this TDR as project context.

Agents should:

- Follow the decision unless a newer TDR supersedes it.
- Preserve the rationale when modifying related code or docs.
- Reference this TDR in work packets when relevant.
- Avoid silently reversing this decision.
- Propose a new TDR if implementation pressure suggests this decision is wrong.
</code></pre><hr><h2>Initial Recommended TDR Backlog</h2><p>The following TDRs should be created early in the Aegis project.</p><h3>TDR-0001: Adopt Clean Architecture as the Default System Boundary Model</h3><p>Decision:</p><p>Aegis should use Clean Architecture and ports/adapters as the default structure for domain logic, application use cases, infrastructure integrations, and external interfaces.</p><p>Reason:</p><p>Aegis must remain understandable, testable, adaptable, and safe for AI-assisted modification.</p><hr><h3>TDR-0002: Make the MVP Local-First but Cloud-Native-Capable</h3><p>Decision:</p><p>The MVP should run locally first, with an architecture that can later evolve into a cloud-native deployment model.</p><p>Reason:</p><p>The project is bootstrapped, solo-developed, and must minimize operational complexity while preserving future enterprise capability.</p><hr><h3>TDR-0003: Treat Evidence as a First-Class System Object</h3><p>Decision:</p><p>Aegis should record evidence for important actions, evaluations, policy checks, tool executions, risk decisions, and reliability claims.</p><p>Reason:</p><p>Aegis is an AI Reliability Control Plane. Its credibility depends on proof, not assertion.</p><hr><h3>TDR-0004: Use Selective CQRS Instead of Universal CQRS</h3><p>Decision:</p><p>CQRS should be used where it creates clarity, auditability, or performance benefits, but should not be applied universally.</p><p>Reason:</p><p>Universal CQRS can add unnecessary complexity during the MVP. Selective CQRS preserves the pattern without overbuilding.</p><hr><h3>TDR-0005: Treat Policy Enforcement as a Boundary, Not an Afterthought</h3><p>Decision:</p><p>Policy checks should be integrated into execution paths where risky actions occur.</p><p>Reason:</p><p>Aegis should enforce reliability, governance, and safety constraints before and during action, not merely report after the fact.</p><hr><h3>TDR-0006: Use Work Packets as Execution Units</h3><p>Decision:</p><p>Aegis work should be planned and executed through work packets with clear scope, acceptance criteria, dependencies, and evidence requirements.</p><p>Reason:</p><p>Work packets provide a reliable bridge between strategy, implementation, review, and AI-agent execution.</p><hr><h3>TDR-0007: Separate Product Doctrine from Implementation Detail</h3><p>Decision:</p><p>Long-lived doctrine should live separately from tactical implementation notes.</p><p>Reason:</p><p>Aegis needs stable principles that survive tool, framework, and deployment changes.</p><hr><h3>TDR-0008: Use Evaluation Gates for MVP Progress</h3><p>Decision:</p><p>The MVP should advance through evaluation gates rather than only feature completion.</p><p>Reason:</p><p>Aegis must prove reliability, control coverage, evidence quality, and decision traceability as it is built.</p><hr><h3>TDR-0009: Use Explicit AI Agent Guidance in Durable Docs</h3><p>Decision:</p><p>Important docs should include clear guidance for AI agents when the doc affects implementation.</p><p>Reason:</p><p>Aegis is expected to be developed with AI assistance. AI agents need durable context and explicit constraints.</p><hr><h3>TDR-0010: Keep GitHub as the Source of Truth for Project Execution</h3><p>Decision:</p><p>Issues, commits, pull requests, work packets, and decision records should connect back to GitHub as the operational source of truth.</p><p>Reason:</p><p>Aegis needs traceable execution history and reviewable change management.</p><hr><h2>TDR Review Process</h2><p>A TDR should be reviewed before implementation when it affects major architecture or product behavior.</p><p>Minimum review questions:</p><ul><li><p>Is the decision clear?</p></li><li><p>Is the decision necessary?</p></li><li><p>Is the decision consistent with the Aegis Laws?</p></li><li><p>Is the decision consistent with the Architecture Doctrine?</p></li><li><p>Are the alternatives fairly represented?</p></li><li><p>Are the risks explicit?</p></li><li><p>Are the acceptance criteria testable?</p></li><li><p>Can an AI agent safely follow this decision?</p></li><li><p>Does the decision need a work packet?</p></li><li><p>Does the decision need a control, policy, or fitness function?</p></li></ul><hr><h2>TDR Acceptance Checklist</h2><p>A TDR is ready to accept when:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> It has a clear title.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> It has a valid status.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> It has a date.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> It identifies the decision owner.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> It explains context.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> It states the decision directly.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> It includes rationale.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> It includes alternatives considered.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> It includes consequences.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> It includes risks and mitigations.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> It includes acceptance criteria.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> It includes reversal criteria.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> It includes AI agent guidance.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> It references related work packets or docs where applicable.</p></li></ul><hr><h2>TDR Implementation Checklist</h2><p>A TDR is implemented when:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Related files have been created or updated.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Related tests have been added or updated.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Related docs have been updated.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Related work packets reference the TDR.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Any affected controls or policies are updated.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Any relevant architecture fitness functions are updated.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Evidence exists showing the decision was applied.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> The TDR status is updated to <code inline="">Implemented</code>.</p></li></ul><hr><h2>How AI Agents Should Use TDRs</h2><p>AI agents working on Aegis should treat TDRs as high-priority project context.</p><p>Agents should not casually override accepted TDRs.</p><p>When an agent is asked to generate code, docs, tests, work packets, policies, or architecture changes, it should check whether a relevant TDR exists.</p><p>If a relevant TDR exists, the agent should:</p><ul><li><p>Follow the TDR.</p></li><li><p>Preserve its intent.</p></li><li><p>Cite it in generated work packets or implementation notes.</p></li><li><p>Avoid contradicting it.</p></li><li><p>Warn the user if a requested change conflicts with the TDR.</p></li><li><p>Recommend a new TDR when a change would alter a durable decision.</p></li></ul><p>If no TDR exists for a major decision, the agent should recommend creating one.</p><hr><h2>Wiki Usage</h2><p>This wiki page is an index and operating guide for TDRs.</p><p>Canonical records should live in the repository.</p><p>Recommended wiki links:</p><ul><li><p>Home</p></li><li><p>Architecture Doctrine</p></li><li><p>Aegis Laws</p></li><li><p>System Overview</p></li><li><p>Control Catalog</p></li><li><p>Risk Register</p></li><li><p>MVP Strategy</p></li><li><p>Work Packets</p></li><li><p>Phase 3 MVP Execution Evaluation Strategy</p></li></ul><hr><h2>Final Rule</h2><p>Aegis should not rely on tribal knowledge.</p><p>If a decision matters, record it.</p><p>If a decision changes the system, connect it to evidence.</p><p>If a decision affects future implementation, make it safe for both humans and AI agents to understand.</p></body></html>