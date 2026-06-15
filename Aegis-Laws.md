Constitutional rules of the AIC Aegis system.

---

## Purpose

The Aegis Laws are the constitutional rules of the system.

Future work packets, implementation decisions, schemas, policies, prompts, tests, demos, and AI agent contributions should preserve these laws.

If a law is violated, the system may still be software, but it is no longer Aegis.

---

## Law 1 — The Model Proposes; the Platform Disposes

The model may classify, summarize, recommend, draft, reason, and propose.

The platform decides, authorizes, records, executes, blocks, escalates, evaluates, and proves.

The model must not directly control:

* credentials,
* durable memory writes,
* irreversible tool execution,
* policy decisions,
* approval decisions,
* final evidence generation,
* or business outcome claims.

---

## Law 2 — No AI Action Without Identity

Every governed run must have:

* `tenant_id`,
* `agent_id`,
* `run_id`,
* `trace_id`.

Without identity, there is no reliable governance, auditability, tenant isolation, or evidence.

---

## Law 3 — No Tool Execution Without Brokered Authorization

Agents do not call tools directly.

Tool execution must pass through the Tool Broker.

The Tool Broker must validate, classify, authorize, deny, approval-gate, execute, filter, and record tool activity.

---

## Law 4 — No Durable Memory Without Admission

The model may propose memory.

Only the Memory Admission Gate can admit durable memory.

Memory must be governed, scoped, sourced, and correctable.

---

## Law 5 — No Sensitive Action Without Policy

Sensitive actions require runtime policy checks.

Policy in documentation or prompts is not enough.

Policy decisions must be executable and recorded.

---

## Law 6 — No High-Risk Action Without Approval or Denial

High-risk tool calls must be approval-gated or denied by default.

Critical actions are blocked by default until explicit governance exists.

---

## Law 7 — No Evidence-Free Governed Run

A governed run must produce evidence or record why evidence is incomplete.

Evidence is a first-class product feature.

---

## Law 8 — No Unattributed Output

Every output should be attributable to:

* run,
* agent,
* model call,
* prompt/config version when available,
* memory/context refs,
* tool result refs,
* policy decision refs,
* timestamp.

---

## Law 9 — No Silent Failure

Failures must be recorded as events.

Aegis should make failure visible, explainable, and reviewable.

---

## Law 10 — No Business-Value Claim Without an Outcome Record

Aegis must not claim business value without an outcome record.

Outcomes may be estimated or verified, but they must be labeled accurately.

---

## Law 11 — No Infrastructure Dependency Inside the Domain Core

The domain core must not depend on:

* model provider SDKs,
* OPA internals,
* Postgres row types,
* Redis clients,
* MCP SDK types,
* OpenTelemetry SDKs,
* UI frameworks,
* cloud SDKs.

---

## Law 12 — No Cross-Tenant Leakage

Every tenant-owned object must be tenant-scoped.

Tenant isolation is required for memory, tools, policy, evidence, evals, feedback, and outcomes.

---

## Law 13 — No Unmanaged Autonomy

Aegis should increase autonomy only when evidence, policy, evals, approvals, feedback, and outcomes justify it.

---

## Law 14 — No Promotion Without Proof

Workflow, prompt, policy, tool, eval, memory-rule, or agent-version changes should not be promoted without relevant gates.

---

## Law 15 — No Architecture Without Doctrine

Major implementation decisions must remain consistent with:

* Architecture Doctrine,
* Aegis Laws,
* Control Catalog,
* Risk Register,
* Product Decision Records,
* ADRs,
* and work packets.

---

## Summary

Aegis does not merely run AI agents.

Aegis governs AI work.

These laws protect that mission.
