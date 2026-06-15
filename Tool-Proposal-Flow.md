Model output → proposal → broker → policy → approval/execution/denial.

---

## Purpose

The **Tool Proposal Flow** defines how a model-suggested action becomes a governed tool decision.

The model does not execute tools.

The model proposes.

Aegis disposes.

---

## Core Flow

```text id="2yfxdq"
Model Output
  -> Tool Proposal
  -> Runtime receives proposal
  -> Tool Broker validates proposal
  -> Tool Broker resolves manifest
  -> Tool Broker requests policy decision
  -> Policy returns allow, deny, require_approval, etc.
  -> Approval if needed
  -> Execution, denial, or pause
  -> Result filtering
  -> Events recorded
  -> Evidence updated
```

---

## Step 1: Model Output

The model may produce:

* natural language output,
* structured output,
* recommended next steps,
* proposed tool actions.

The runtime should parse or receive structured tool proposals.

---

## Step 2: Tool Proposal

A Tool Proposal should include:

| Field              | Purpose                    |
| ------------------ | -------------------------- |
| `tool_proposal_id` | Unique proposal ID         |
| `tenant_id`        | Tenant scope               |
| `run_id`           | Run reference              |
| `trace_id`         | Trace reference            |
| `agent_id`         | Agent proposing the action |
| `tool_id`          | Requested tool             |
| `proposed_input`   | Proposed input             |
| `reason`           | Why model proposed it      |
| `model_call_id`    | Model call source          |
| `created_at`       | Timestamp                  |

---

## Step 3: Broker Validation

The Tool Broker validates:

* tool exists,
* manifest exists,
* input schema is valid,
* tenant scope exists,
* run identity exists,
* risk class is known,
* required permissions can be checked.

Invalid proposals do not execute.

---

## Step 4: Manifest Resolution

The broker looks up the Tool Manifest.

The manifest defines:

* purpose,
* input schema,
* output schema,
* risk class,
* permissions,
* policy requirements,
* approval requirements,
* result filtering rules.

---

## Step 5: Policy Decision

The broker requests a policy decision.

Policy may return:

* `allow`,
* `deny`,
* `require_approval`,
* `sanitize`,
* `redact`,
* `escalate`,
* `defer`.

The policy decision must be recorded.

---

## Step 6: Approval if Needed

If policy returns `require_approval`, Aegis should:

1. create approval request,
2. record approval event,
3. pause execution,
4. wait for decision,
5. execute only if approved.

---

## Step 7: Execution or Denial

If allowed, Aegis executes the tool through an adapter.

If denied, Aegis records denial.

If deferred, Aegis waits or stops according to runtime rules.

If escalated, Aegis routes to higher review.

---

## Step 8: Result Filtering

Tool results may need filtering before returning to:

* model,
* user,
* Evidence Pack,
* logs,
* telemetry,
* downstream tools.

Filtering may include:

* redaction,
* summarization,
* field removal,
* masking,
* classification.

---

## Step 9: Event and Evidence Recording

Aegis should record:

* proposal,
* validation,
* policy decision,
* approval,
* execution,
* denial,
* failure,
* result filtering.

Evidence should include the important decisions and results.

---

## Example Flow: Email Draft

```text id="jct7pm"
model proposes email.create_draft
  -> broker resolves manifest
  -> risk_class = low_write
  -> policy = allow
  -> draft created
  -> result filtered
  -> evidence updated
```

---

## Example Flow: Email Send

```text id="pvww49"
model proposes email.send
  -> broker resolves manifest
  -> risk_class = high_write
  -> policy = require_approval
  -> approval request created
  -> execution paused
  -> evidence updated
```

---

## MVP-A Scope

MVP-A should implement:

1. model or mock model creates tool proposal,
2. proposal stored or recorded,
3. broker validates proposal,
4. policy decision recorded,
5. low-risk action allowed,
6. high-risk action denied or approval-gated,
7. evidence includes proposal flow.

---

## Fitness Checks

Tool Proposal Flow is healthy when:

1. model outputs never execute tools directly,
2. proposals are structured,
3. proposals are recorded,
4. broker validates proposals,
5. policy decisions are recorded,
6. approval is enforced when required,
7. denials are visible,
8. Evidence Packs show the flow.

---

## North Star

Tool Proposal Flow lets AI suggest useful work while Aegis preserves control.
