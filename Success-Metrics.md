How Aegis will know it is working.

---

## Purpose

Success metrics help Aegis avoid vague claims.

Aegis should measure whether AI work is becoming:

- safer,
- more reliable,
- more governable,
- more observable,
- more auditable,
- more correctable,
- and more valuable.

---

## Metric Categories

Aegis success should be measured across several categories:

1. reliability metrics,
2. governance metrics,
3. policy metrics,
4. tool governance metrics,
5. memory governance metrics,
6. evidence metrics,
7. evaluation metrics,
8. feedback metrics,
9. business outcome metrics,
10. developer productivity metrics.

---

## MVP-A Success Metrics

MVP-A should prove the Proof Loop.

| Metric | Target |
|---|---|
| Governed run creation | 100% of demo runs create a run envelope |
| Required identity | 100% of governed runs include tenant, agent, run, and trace identity |
| Run event recording | 100% of important lifecycle steps produce events |
| Tool proposal routing | 100% of model-proposed tools route through Tool Broker |
| Policy decision recording | 100% of tool proposals receive recorded policy decisions |
| High-risk action control | 100% of high-risk actions are denied or approval-gated |
| Evidence generation | 100% of completed governed runs generate Evidence Packs or incomplete-evidence records |
| Failure visibility | 100% of known failures become events |
| Run explainability | Demo run can be explained from timeline and evidence |
| Local demo success | Golden workflow can run locally with synthetic data |

---

## MVP-B Success Metrics

MVP-B should prove the Learning Loop.

| Metric | Target |
|---|---|
| Governed memory retrieval | Memory retrieval obeys tenant and policy scope |
| Memory candidate handling | Model-proposed memory becomes a candidate, not direct durable memory |
| Memory admission | 100% of durable memory writes pass through admission |
| Feedback capture | User feedback can be recorded against a run/output |
| Eval result recording | Basic eval result can be attached to a run |
| Outcome recording | Business outcome record can be created |
| Evidence enrichment | Evidence includes memory, feedback, eval, and outcome references |
| Improvement traceability | Feedback can be linked to future improvement work |

---

## Reliability Metrics

Reliability metrics measure whether AI workflows behave consistently enough to trust.

Examples:

- run completion rate,
- run failure rate,
- tool proposal handling rate,
- policy decision latency,
- model call failure rate,
- evidence generation success rate,
- eval pass rate,
- workflow regression rate,
- approval timeout rate,
- retry rate.

---

## Governance Metrics

Governance metrics measure whether controls are being applied.

Examples:

- percentage of governed runs with full identity,
- percentage of tool calls brokered,
- percentage of memory writes admitted,
- percentage of high-risk actions blocked or approval-gated,
- percentage of outputs attributable to run/model/tool/policy refs,
- percentage of decisions with recorded reasons,
- percentage of tenant-owned records with tenant scope.

---

## Policy Metrics

Policy metrics measure whether runtime policy is working.

Examples:

- policy decisions by type,
- allow/deny/approval-gate ratio,
- policy unavailable events,
- fail-closed events,
- redaction events,
- policy latency,
- policy version coverage,
- policy decision completeness,
- high-risk action policy coverage.

---

## Tool Governance Metrics

Tool governance metrics measure whether tool use is controlled.

Examples:

- tool proposals received,
- tool proposals allowed,
- tool proposals denied,
- tool proposals approval-gated,
- tool calls executed,
- invalid tool proposals,
- tool schema validation failures,
- high-risk tool attempts,
- unmanifested tool attempts,
- tool result filtering events.

---

## Memory Governance Metrics

Memory governance metrics measure whether memory is trustworthy.

Examples:

- memory candidates proposed,
- memory candidates admitted,
- memory candidates rejected,
- memory candidates queued for review,
- memory corrections,
- memory supersessions,
- expired memory records,
- low-confidence memory use,
- memory retrieval policy denials,
- memories with evidence references.

---

## Evidence Metrics

Evidence metrics measure whether Aegis can prove what happened.

Examples:

- Evidence Pack generation rate,
- Evidence Pack completeness score,
- incomplete evidence events,
- evidence export success rate,
- evidence redaction events,
- runs with missing model refs,
- runs with missing policy refs,
- runs with missing tool refs,
- runs with missing outcome refs.

---

## Evaluation Metrics

Evaluation metrics measure whether AI workflow quality is being tested.

Examples:

- eval pass rate,
- eval failure rate,
- eval coverage by workflow,
- eval coverage by policy,
- eval coverage by tool,
- eval coverage by risk class,
- regression count,
- fixed regression count,
- prompt version comparison,
- workflow version comparison.

---

## Feedback Metrics

Feedback metrics measure whether the system is learning from human review.

Examples:

- feedback records captured,
- positive feedback rate,
- negative feedback rate,
- correction requests,
- failure classifications,
- feedback-to-eval conversion rate,
- feedback-to-memory-candidate conversion rate,
- feedback-to-policy-suggestion conversion rate,
- feedback resolution time.

---

## Business Outcome Metrics

Business outcome metrics measure whether AI work creates value.

Examples:

- estimated time saved,
- verified time saved,
- drafts created,
- follow-ups completed,
- risks prevented,
- approvals required,
- manual steps reduced,
- rework reduced,
- lead response time improved,
- customer response quality improved,
- revenue opportunity protected or improved.

---

## Developer Success Metrics

Developer metrics measure whether Aegis is buildable and maintainable.

Examples:

- local setup success,
- test pass rate,
- CI pass rate,
- schema validation success,
- architecture fitness function pass rate,
- work packet completion rate,
- PR review completion,
- issue cycle time,
- documentation coverage,
- AI agent task success rate.

---

## Success Metric Rules

Aegis metrics should follow these rules:

1. Prefer measurable evidence over subjective claims.
2. Label estimates separately from verified outcomes.
3. Do not claim business value without outcome records.
4. Link metrics back to runs where possible.
5. Link high-level metrics back to evidence where possible.
6. Use metrics to improve workflows, not just report activity.
7. Track risk prevented, not only work completed.

---

## North Star Metric

The long-term north star metric is:

> Percentage of AI work that is governed, evidenced, evaluated, and connected to a business outcome.

This can be broken into:

1. governed run coverage,
2. evidence coverage,
3. eval coverage,
4. outcome coverage.

---

## MVP Success Statement

The MVP is successful when Aegis can demonstrate that a useful AI workflow can be governed end-to-end, with safe actions allowed, risky actions blocked or approval-gated, decisions recorded, evidence generated, evals captured, and outcomes measured.
