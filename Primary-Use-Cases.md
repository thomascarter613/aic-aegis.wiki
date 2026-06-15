Jobs Aegis should support.

---

## Overview

Aegis exists to govern AI work inside real business operations.

The primary use cases should prove that Aegis can make AI workflows:

- safer,
- more observable,
- more auditable,
- more correctable,
- more measurable,
- and more useful.

The MVP should focus on one canonical workflow first, then expand into adjacent use cases.

---

## Use Case 1: Governed Sales/Ops Assistant

### Description

A synthetic customer conversation is submitted to Aegis.

The AI summarizes the conversation, identifies important details, recommends next steps, drafts follow-up, proposes CRM updates, and suggests whether an email should be sent.

Aegis governs the workflow.

### Aegis Responsibilities

Aegis should:

- create a governed run,
- attach tenant, agent, run, and trace identity,
- retrieve allowed memory,
- call a model or mock model,
- receive proposed tool calls,
- route tool proposals through the Tool Broker,
- allow safe draft actions,
- block or approval-gate risky actions such as `email.send`,
- generate evidence,
- run evals,
- capture feedback,
- and record business outcomes.

### Value

This use case proves:

- tool governance,
- policy enforcement,
- evidence generation,
- approval gates,
- evals,
- feedback,
- and outcome tracking.

---

## Use Case 2: Evidence-Backed AI Workflows

### Description

A business wants proof of what an AI workflow did.

Aegis generates an Evidence Pack that explains the run.

### Evidence Should Include

- who requested the work,
- what was requested,
- which workflow ran,
- what memory was used,
- what model was called,
- what tools were proposed,
- what policy decisions occurred,
- what was allowed or denied,
- what output was produced,
- what evals ran,
- what feedback was captured,
- and what outcome resulted.

### Value

This use case helps teams trust, review, debug, audit, and improve AI work.

---

## Use Case 3: Brokered Tool Execution

### Description

An AI model proposes tool actions.

Aegis decides whether those proposed actions should be allowed, denied, transformed, or approval-gated.

### Example Tools

- `crm.read_contact`,
- `crm.suggest_update`,
- `email.create_draft`,
- `email.send`,
- `memory.propose_candidate`,
- `evidence.generate_pack`.

### Value

This use case prevents unmanaged AI tool use.

It proves that AI can propose useful work without directly executing risky actions.

---

## Use Case 4: Runtime Policy Enforcement

### Description

Aegis evaluates policy during AI execution.

Policy does not live only in documents or prompts.

Policy becomes a runtime decision.

### Example Decisions

- `allow`,
- `deny`,
- `require_approval`,
- `sanitize`,
- `redact`,
- `escalate`,
- `defer`.

### Value

This use case proves that Aegis can enforce operational boundaries while AI work is happening.

---

## Use Case 5: Governed Memory

### Description

AI workflows need memory, but memory must be controlled.

Aegis governs memory retrieval, memory candidates, memory admission, correction, supersession, and expiration.

### Value

This use case prevents memory from becoming an untrusted vector dump.

It ensures memory has:

- source,
- scope,
- tenant ownership,
- sensitivity,
- confidence,
- lifecycle status,
- and provenance.

---

## Use Case 6: Human Approval for Risky Actions

### Description

AI may propose high-risk actions.

Aegis pauses those actions until a human or authorized policy grants approval.

### Example

The AI proposes:

> Send this follow-up email to the customer.

Aegis determines that `email.send` is high risk and requires approval.

### Value

This use case keeps humans in control when AI proposes externally visible or high-impact actions.

---

## Use Case 7: Eval-Gated Workflow Improvement

### Description

Aegis evaluates workflows, prompts, policies, tool manifests, and memory rules before promotion.

### Value

This use case prevents unsafe or low-quality changes from being promoted without proof.

It supports the Aegis Law:

> No promotion without proof.

---

## Use Case 8: Feedback-to-Improvement Loop

### Description

Users provide structured feedback on AI outputs, tool decisions, memory, or evidence.

Aegis converts feedback into:

- failure classifications,
- eval cases,
- memory candidates,
- policy suggestions,
- prompt improvements,
- or workflow changes.

### Value

This use case makes AI workflows correctable and improvable.

---

## Use Case 9: Business Outcome Tracking

### Description

Aegis records whether AI work produced measurable business value.

Examples include:

- time saved,
- draft created,
- follow-up completed,
- risk prevented,
- approval required,
- eval passed,
- human feedback score.

### Value

This use case prevents vague ROI claims.

It supports the Aegis Law:

> No business-value claim without an outcome record.

---

## Use Case 10: AI Implementation Consulting Delivery

### Description

AIC or an AI consultant uses Aegis to deliver governed AI workflows to clients.

Aegis provides:

- reusable workflow patterns,
- governance controls,
- evidence packs,
- eval results,
- feedback records,
- and outcome reports.

### Value

This use case turns Aegis into reusable consulting infrastructure.

---

## Use Case Priority

Early use case priority:

1. Governed Sales/Ops Assistant,
2. brokered tool execution,
3. runtime policy enforcement,
4. Evidence Pack generation,
5. basic eval result,
6. business outcome record,
7. governed memory admission.

Later use cases can expand after the proof loop is working.
