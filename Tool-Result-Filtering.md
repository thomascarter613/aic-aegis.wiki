How tool outputs are sanitized before returning to the model or user.

---

## Purpose

Tool Result Filtering defines how Aegis handles data returned from tools.

Tool results may contain sensitive, excessive, irrelevant, or unsafe information.

Aegis should filter tool results before returning them to:

* model,
* user,
* evidence,
* logs,
* telemetry,
* downstream tools.

---

## Core Principle

> Tool results are not automatically safe to reuse.

A tool result may need to be:

* redacted,
* sanitized,
* summarized,
* classified,
* masked,
* truncated,
* denied,
* withheld.

---

## Why Filtering Matters

Tool results may contain:

* personal information,
* credentials,
* internal notes,
* confidential business data,
* unrelated records,
* cross-tenant data,
* regulated data,
* excessive context,
* sensitive identifiers.

Returning raw tool results to the model can create risk.

---

## Filtering Responsibilities

Tool Result Filtering should:

* inspect tool output,
* apply data classification,
* apply policy,
* remove secrets,
* redact sensitive fields,
* enforce tenant scope,
* reduce excessive data,
* preserve useful context,
* record filtering decisions,
* update evidence.

---

## Filtering Flow

```text id="8z7f91"
tool executed
  -> raw result returned to adapter
  -> result classified
  -> policy/filtering rules applied
  -> sensitive fields removed or masked
  -> safe result produced
  -> result returned to runtime/model/user
  -> filtering event recorded
  -> evidence updated
```

---

## Filtering Actions

Initial filtering actions:

| Action      | Meaning                                    |
| ----------- | ------------------------------------------ |
| `allow`     | Return result as-is                        |
| `redact`    | Remove sensitive fields                    |
| `mask`      | Partially hide sensitive values            |
| `summarize` | Return concise summary instead of raw data |
| `truncate`  | Limit result size                          |
| `deny`      | Do not return result                       |
| `classify`  | Attach sensitivity classification          |
| `transform` | Convert to safer shape                     |

---

## Redaction Examples

Examples of fields to redact:

* passwords,
* API keys,
* tokens,
* private keys,
* SSNs,
* payment data,
* health data,
* unrelated customer records,
* internal-only notes,
* restricted identifiers.

---

## Result Filtering Record

Filtering should be recorded when meaningful.

Fields may include:

| Field                | Purpose                       |
| -------------------- | ----------------------------- |
| `filtering_id`       | Unique filtering decision     |
| `tenant_id`          | Tenant scope                  |
| `run_id`             | Run reference                 |
| `trace_id`           | Trace reference               |
| `tool_call_id`       | Tool call reference           |
| `action`             | Redact, mask, summarize, etc. |
| `reason`             | Why filtering occurred        |
| `policy_decision_id` | Policy reference              |
| `created_at`         | Timestamp                     |

---

## Filtering and Evidence

Evidence should include enough information to understand filtering without leaking sensitive content.

Evidence may show:

* filtering occurred,
* why it occurred,
* what policy applied,
* which fields were redacted by category,
* safe result summary.

Evidence should not expose the sensitive data it removed.

---

## Filtering and Model Context

Aegis should avoid sending raw sensitive tool results into model context.

Before model reuse, results should be evaluated for:

* relevance,
* sensitivity,
* tenant scope,
* confidence,
* allowed purpose,
* prompt necessity.

---

## MVP-A Filtering Scope

MVP-A may implement simple filtering.

Minimum:

1. tool result shape is controlled,
2. sensitive fields are not returned,
3. filtering event can be recorded,
4. Evidence Pack can mention filtering.

---

## Future Filtering Scope

Later versions may add:

* data classification engine,
* policy-driven redaction,
* field-level filters,
* tenant-specific rules,
* evidence export filtering,
* model-context filtering,
* PII detection,
* audit-safe summaries.

---

## Fitness Checks

Tool Result Filtering is healthy when:

1. raw tool output is not blindly reused,
2. sensitive fields can be redacted,
3. filtering decisions are recorded,
4. model context receives safe results,
5. evidence avoids leaking secrets,
6. filtering obeys policy,
7. cross-tenant data is denied.

---

## North Star

Tool Result Filtering lets Aegis use tool outputs without turning them into data leaks.
