Command/query separation where useful for **AIC Aegis**.

---

## Purpose

Aegis uses **selective CQRS**.

CQRS means Command Query Responsibility Segregation.

Commands change state.

Queries read or assemble data.

Aegis should use CQRS where it improves clarity, safety, auditability, and scalability.

It should not use CQRS as unnecessary ceremony.

---

## Why CQRS Fits Aegis

Aegis has many controlled state changes:

* creating runs,
* appending events,
* proposing tools,
* recording policy decisions,
* requesting approvals,
* admitting memory,
* generating evidence,
* recording evals,
* capturing feedback,
* recording outcomes.

These state changes should be explicit and controlled.

Aegis also has many read views:

* run timeline,
* evidence pack,
* pending approvals,
* eval summary,
* memory candidates,
* outcome summary,
* control coverage,
* audit trail.

Separating commands from queries keeps responsibilities clear.

---

## Commands

Commands change system state.

Examples:

* `CreateRun`,
* `StartRun`,
* `AppendRunEvent`,
* `ProposeToolCall`,
* `BrokerToolCall`,
* `RequestApproval`,
* `RecordPolicyDecision`,
* `ExecuteToolCall`,
* `DenyToolCall`,
* `GenerateEvidencePack`,
* `RunEvaluation`,
* `CaptureFeedback`,
* `ProposeMemoryCandidate`,
* `AdmitMemoryCandidate`,
* `RejectMemoryCandidate`,
* `RecordBusinessOutcome`,
* `CompleteRun`,
* `FailRun`.

---

## Queries

Queries read, assemble, or project data.

Examples:

* `GetRun`,
* `GetRunTimeline`,
* `GetEvidencePack`,
* `GetEvidenceSummary`,
* `ListPendingApprovals`,
* `ListMemoryCandidates`,
* `GetEvalResults`,
* `GetOutcomeSummary`,
* `GetControlCoverage`,
* `GetPolicyDecisionHistory`,
* `GetToolCallHistory`.

---

## Command Rules

Commands should:

1. validate input,
2. enforce invariants,
3. call policy when needed,
4. emit events when state changes,
5. record decisions,
6. fail explicitly,
7. return useful identifiers,
8. avoid silently skipping important work.

---

## Query Rules

Queries should:

1. avoid changing state,
2. assemble useful read models,
3. respect tenant scope,
4. filter sensitive data,
5. support audit and review,
6. include enough context for humans,
7. avoid leaking internal infrastructure details.

---

## Where CQRS Is Useful

CQRS is useful for:

* run lifecycle,
* tool broker decisions,
* approval flows,
* evidence generation,
* memory admission,
* eval results,
* feedback records,
* outcome records.

---

## Where CQRS May Be Too Much

CQRS may be unnecessary for simple static reference data.

Examples:

* reading enum values,
* listing available evidence levels,
* loading local demo configuration,
* simple non-critical lookup tables.

Use judgment.

Aegis uses selective CQRS, not ceremonial CQRS.

---

## MVP-A Command Set

MVP-A should likely include:

1. `CreateRun`,
2. `AppendRunEvent`,
3. `CallModel`,
4. `ProposeToolCall`,
5. `BrokerToolCall`,
6. `RecordPolicyDecision`,
7. `RequestApproval` or `DenyToolCall`,
8. `GenerateEvidencePack`,
9. `CompleteRun`,
10. `FailRun`.

---

## MVP-A Query Set

MVP-A should likely include:

1. `GetRun`,
2. `GetRunTimeline`,
3. `GetEvidencePack`,
4. `ListToolCallsForRun`,
5. `ListPolicyDecisionsForRun`.

---

## Event Relationship

Commands often produce events.

Example:

```text
Command: BrokerToolCall
  -> Event: tool.proposed
  -> Event: policy.decided
  -> Event: tool.denied OR approval.requested OR tool.executed
```

Queries often read events.

Example:

```text
Query: GetRunTimeline
  -> reads run_events
  -> returns ordered human-readable timeline
```

---

## North Star

Selective CQRS helps Aegis make controlled writes explicit and human review easy.
