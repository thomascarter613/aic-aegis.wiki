Request → run → policy → model → tool broker → evidence → eval → feedback → outcome.

---

## Purpose

The **Core Runtime Loop** is the canonical execution path for AIC Aegis.

It defines how a request becomes governed AI work.

Aegis does not merely call a model.

Aegis creates a governed run, applies policy, controls tools, records events, generates evidence, evaluates behavior, captures feedback, and records business outcomes.

---

## Core Runtime Flow

```text
request
  -> create run envelope
  -> record run.created
  -> attach tenant, agent, run, and trace identity
  -> retrieve governed memory when applicable
  -> perform policy checks
  -> call model or mock model
  -> receive model output and tool proposals
  -> route tool proposals to Tool Broker
  -> allow, deny, or require approval
  -> execute safe actions or pause risky actions
  -> generate Evidence Pack
  -> run eval
  -> capture feedback
  -> propose or admit memory if applicable
  -> record business outcome
  -> complete run
```

---

## Runtime Principle

The core runtime principle is:

> **The model proposes; the platform disposes.**

The model may summarize, reason, draft, and propose actions.

The platform decides what happens.

---

## Runtime Responsibilities

The runtime loop must coordinate:

* run identity,
* run state,
* run events,
* model calls,
* memory retrieval,
* tool proposals,
* policy decisions,
* approvals,
* tool execution or denial,
* evidence generation,
* eval execution,
* feedback capture,
* business outcome recording.

---

## Required Runtime Guarantees

Every governed run should guarantee:

1. identity is attached,
2. important state changes are recorded,
3. tool proposals are brokered,
4. sensitive actions receive policy decisions,
5. high-risk actions are blocked or approval-gated,
6. evidence is generated or incompleteness is recorded,
7. failures are visible,
8. outcomes are recorded before business value is claimed.

---

## MVP-A Runtime Loop

MVP-A should prove the minimum runtime loop:

```text
synthetic request
  -> create run
  -> call mock model
  -> receive tool proposal
  -> broker tool proposal
  -> policy decision
  -> block or approval-gate risky action
  -> generate evidence
  -> complete run
```

---

## MVP-B Runtime Loop

MVP-B should extend the loop:

```text
MVP-A loop
  -> governed memory retrieval
  -> memory candidate proposal
  -> feedback capture
  -> eval result
  -> business outcome record
```

---

## Runtime Loop Success Criteria

The runtime loop is successful when a reviewer can inspect a run and answer:

1. What was requested?
2. Who requested it?
3. Which agent or workflow handled it?
4. What model was called?
5. What tools were proposed?
6. What policy decisions occurred?
7. What was allowed, denied, or approval-gated?
8. What evidence was generated?
9. What evals ran?
10. What outcome was recorded?

---

## North Star

The Core Runtime Loop exists to make AI work governed from request to outcome.
