What tools may and may not do.

---

## Purpose

Tool Execution Boundaries define what tools are allowed to do, under what conditions, and through which control points.

Aegis must ensure that tools do not become uncontrolled extensions of model output.

---

## Core Boundary

Models and agents may propose tool use.

Only the Tool Broker may authorize execution.

```text id="nkd9p6"
Model / Agent
  -> proposal only

Tool Broker
  -> authorize / deny / approval-gate / execute
```

---

## What Tools May Do

Tools may perform actions explicitly declared in their manifests.

Examples:

* read permitted records,
* create drafts,
* suggest updates,
* create internal tasks,
* retrieve allowed memory,
* generate evidence,
* run evals,
* update safe internal state when policy permits.

---

## What Tools May Not Do

Tools may not:

* execute without a manifest,
* execute without broker authorization,
* bypass policy,
* bypass approval,
* access cross-tenant data,
* return secrets to the model,
* ignore input schema,
* perform undeclared side effects,
* exceed declared permissions,
* mutate durable memory directly unless explicitly governed,
* perform high-risk actions without approval or denial.

---

## Boundary Types

Aegis should define several boundaries:

| Boundary            | Purpose                                           |
| ------------------- | ------------------------------------------------- |
| Identity Boundary   | Tool calls must include tenant, run, trace, agent |
| Manifest Boundary   | Tool behavior must be declared                    |
| Schema Boundary     | Inputs and outputs must match schemas             |
| Permission Boundary | Tool requires explicit permissions                |
| Policy Boundary     | Sensitive actions require policy                  |
| Approval Boundary   | High-risk actions require approval or denial      |
| Tenant Boundary     | No cross-tenant access                            |
| Result Boundary     | Tool outputs must be filtered when needed         |
| Evidence Boundary   | Tool activity must be recorded                    |

---

## Identity Boundary

Every tool call should include:

* `tenant_id`,
* `run_id`,
* `trace_id`,
* `agent_id`,
* `tool_id`.

Without identity, the tool should not execute.

---

## Manifest Boundary

No manifest means no execution.

The manifest defines:

* purpose,
* risk,
* schema,
* permissions,
* policy requirements,
* side effects,
* approval rules,
* evidence fields.

---

## Policy Boundary

Sensitive tools require policy decisions.

Examples:

* external communication,
* business record mutation,
* evidence export,
* memory mutation,
* sensitive data access.

---

## Approval Boundary

High-risk tools require approval or denial.

Examples:

* `email.send`,
* payment,
* deletion,
* regulated export,
* customer-impacting action.

---

## Result Boundary

Tool results may need filtering before use.

A tool result should not automatically go back into:

* model context,
* final output,
* evidence export,
* logs,
* downstream tool calls.

Aegis should filter as needed.

---

## MVP Boundaries

MVP-A should enforce:

1. no tool execution without broker,
2. manifest required,
3. risk class required,
4. policy decision required,
5. high-risk blocked or approval-gated,
6. tool events recorded,
7. evidence updated.

---

## Boundary Violation Examples

| Violation                        | Expected Aegis Behavior |
| -------------------------------- | ----------------------- |
| Missing manifest                 | Deny                    |
| Unknown risk class               | Deny or escalate        |
| Missing tenant ID                | Deny                    |
| Policy unavailable for high risk | Fail closed             |
| Approval required but missing    | Do not execute          |
| Tool returns sensitive data      | Filter or redact        |
| Cross-tenant access attempted    | Deny and record         |

---

## Fitness Checks

Tool Execution Boundaries are healthy when:

1. tools cannot bypass broker,
2. tools cannot bypass policy,
3. tools cannot bypass approval,
4. tools cannot access cross-tenant data,
5. undeclared side effects are blocked,
6. tool results are filtered,
7. violations become events.

---

## North Star

Tool Execution Boundaries let AI use tools without surrendering control of the business.
