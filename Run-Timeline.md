Human-readable view of what happened during a run.

---

## Purpose

The **Run Timeline** presents the events of a governed AI run in a human-readable sequence.

It helps users, developers, operators, auditors, and AI agents understand what happened.

The timeline is built from Run Events and related records.

---

## What the Timeline Shows

A Run Timeline should show:

* when the run started,
* who or what initiated it,
* what model was called,
* what memory was retrieved,
* what tools were proposed,
* what policy decisions occurred,
* what approvals were requested,
* what actions were allowed or denied,
* what evidence was generated,
* what evals ran,
* what feedback was captured,
* what outcome was recorded,
* when the run completed or failed.

---

## Timeline Example

```text
12:00:00  run.created
          Run created for Governed Sales/Ops Assistant.

12:00:01  run.started
          Runtime started workflow execution.

12:00:03  model.call_completed
          Mock model generated summary and proposed actions.

12:00:04  tool.proposed
          Model proposed email.create_draft.

12:00:04  policy.decided
          Policy allowed email.create_draft.

12:00:05  tool.proposed
          Model proposed email.send.

12:00:05  policy.decided
          Policy required approval for email.send.

12:00:06  approval.requested
          Human approval requested for high-risk email send.

12:00:08  evidence.generated
          Evidence Pack generated.

12:00:09  eval.completed
          Basic eval passed.

12:00:10  outcome.recorded
          Estimated 8 minutes saved and one risk prevented.

12:00:11  run.completed
          Run completed with approval pending.
```

---

## Timeline Sources

The timeline may read from:

* `run_events`,
* model call records,
* tool call records,
* policy decision records,
* approval records,
* evidence records,
* eval results,
* feedback records,
* outcome records.

---

## Timeline Requirements

A Run Timeline should be:

* ordered,
* tenant-scoped,
* trace-linked,
* human-readable,
* evidence-linked,
* safe for display,
* redacted when necessary,
* complete enough to explain the run.

---

## Timeline Entry Shape

A timeline entry may include:

| Field          | Purpose                               |
| -------------- | ------------------------------------- |
| `timestamp`    | When the event occurred               |
| `event_type`   | What happened                         |
| `title`        | Human-readable title                  |
| `summary`      | Short explanation                     |
| `actor`        | Who or what caused it                 |
| `decision`     | Policy or approval result if relevant |
| `risk_class`   | Tool/action risk when relevant        |
| `evidence_ref` | Evidence reference                    |
| `details_ref`  | Link to full details                  |

---

## Timeline and Evidence

The timeline should feed the Evidence Pack.

The Evidence Pack may include:

* concise timeline,
* important decisions,
* denied actions,
* approvals,
* failures,
* final outcome.

---

## Timeline and Debugging

Developers should use the timeline to debug:

* missing policy checks,
* unexpected denials,
* invalid tool proposals,
* failed model calls,
* evidence incompleteness,
* eval failures,
* missing outcome records.

---

## MVP-A Timeline Scope

MVP-A timeline should show:

1. run creation,
2. model response,
3. tool proposal,
4. policy decision,
5. approval required or denial,
6. evidence generation,
7. run completion or failure.

---

## Timeline Fitness Checks

The timeline is healthy when:

1. events appear in correct order,
2. every important decision is visible,
3. failures are visible,
4. high-risk actions are visible,
5. evidence links are available,
6. tenant isolation is preserved,
7. sensitive details are redacted.

---

## North Star

The Run Timeline exists so a human can understand a governed AI run without reading raw logs.
