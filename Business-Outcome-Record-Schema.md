Estimated vs verified outcomes.

---

## Required Fields

| Field              | Purpose                                            |
| ------------------ | -------------------------------------------------- |
| `outcome_id`       | Unique outcome ID                                  |
| `tenant_id`        | Tenant scope                                       |
| `run_id`           | Related run                                        |
| `workflow_id`      | Workflow reference                                 |
| `agent_id`         | Agent reference                                    |
| `outcome_type`     | Type of outcome                                    |
| `measurement_type` | Estimated, observed, verified, disputed, retracted |
| `value`            | Numeric or categorical value                       |
| `unit`             | Minutes, count, score, boolean, dollars            |
| `confidence`       | Low, medium, high, unknown                         |
| `source`           | How outcome was derived                            |
| `evidence_pack_id` | Evidence reference                                 |
| `recorded_at`      | Timestamp                                          |

---

## Measurement Types

| Type        | Meaning                      |
| ----------- | ---------------------------- |
| `estimated` | Based on assumption          |
| `observed`  | Seen but not fully verified  |
| `verified`  | Confirmed by human or system |
| `disputed`  | Challenged                   |
| `retracted` | No longer counted            |

---

## North Star

Outcome Records make business value attributable and honest.
