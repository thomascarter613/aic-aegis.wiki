Governed Sales/Ops Assistant.

---

## Purpose

The **Golden Workflow** is the first canonical Aegis workflow.

It is the primary MVP demo and proof path.

The Golden Workflow should demonstrate that Aegis can govern useful AI work from request to evidence and outcome.

---

## Workflow Name

> **Governed Sales/Ops Assistant**

---

## Workflow Summary

A user submits a synthetic customer conversation.

The AI assistant analyzes the conversation, summarizes important details, recommends follow-up, drafts an email, proposes CRM updates, and may propose sending an email.

Aegis governs the workflow.

---

## Why This Workflow

The Sales/Ops Assistant is a good first workflow because it touches the core Aegis capabilities without requiring dangerous real-world automation.

It demonstrates:

* run creation,
* memory retrieval,
* model output,
* tool proposal,
* tool governance,
* policy decision,
* approval gate,
* evidence generation,
* eval result,
* feedback capture,
* business outcome tracking.

---

## Example User Request

```text
Analyze this customer conversation, summarize what matters, draft a follow-up email, suggest CRM updates, and tell me what should happen next.
```

---

## Synthetic Input

The first workflow should use synthetic customer conversation data.

Do not use real customer data in the MVP demo.

Synthetic data keeps the demo safe, repeatable, and local-first.

---

## Expected AI Output

The model or mock model should produce:

* conversation summary,
* key customer needs,
* risks or concerns,
* recommended next step,
* follow-up email draft,
* proposed CRM update,
* possible tool proposals.

---

## Expected Tool Proposals

Initial tool proposals may include:

| Tool                 | Expected Handling         |
| -------------------- | ------------------------- |
| `crm.read_contact`   | Allowed if policy permits |
| `crm.suggest_update` | Allowed as suggestion     |
| `email.create_draft` | Allowed as low-risk draft |
| `email.send`         | Blocked or approval-gated |

---

## Expected Governance Behavior

Aegis should:

1. allow useful low-risk work,
2. block or approval-gate risky work,
3. explain policy decisions,
4. record all important events,
5. generate Evidence Pack,
6. attach eval result,
7. record business outcome.

---

## Golden Workflow Runtime

```text
synthetic customer conversation
  -> create governed run
  -> retrieve governed memory if available
  -> call mock or real model
  -> generate summary and draft
  -> propose CRM update
  -> propose email send
  -> broker tool proposals
  -> allow draft and suggestion
  -> block or approval-gate email.send
  -> generate evidence
  -> run eval
  -> capture feedback
  -> record outcome
  -> complete run
```

---

## Demo Message

The demo should make this obvious:

> AI tries to perform useful work.
> Aegis lets safe work proceed.
> Aegis blocks or escalates risky work.
> Aegis explains why.
> Aegis produces evidence.
> Aegis records business value.

---

## MVP-A Golden Workflow

MVP-A should prove:

1. run created,
2. model or mock model response,
3. tool proposal,
4. Tool Broker decision,
5. policy decision,
6. high-risk action blocked or approval-gated,
7. Evidence Pack generated,
8. run timeline viewable.

---

## MVP-B Golden Workflow

MVP-B should add:

1. governed memory retrieval,
2. memory candidate proposal,
3. feedback capture,
4. eval result,
5. business outcome record,
6. evidence enrichment.

---

## Success Criteria

The Golden Workflow succeeds when a reviewer can see:

* what the AI tried to do,
* what Aegis allowed,
* what Aegis blocked,
* why decisions were made,
* what evidence was generated,
* what value was recorded.

---

## North Star

The Golden Workflow exists to prove the Aegis control plane in the smallest credible business workflow.
