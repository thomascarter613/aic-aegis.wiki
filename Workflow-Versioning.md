How workflows change over time.

---

## Purpose

Workflow Versioning defines how Aegis tracks changes to AI workflows.

AI workflows should not change silently.

Changes should be versioned, evaluated, documented, and promoted only when they meet quality and safety expectations.

---

## Why Workflow Versioning Matters

AI workflows may change when teams update:

* prompts,
* model providers,
* tools,
* tool manifests,
* policies,
* memory rules,
* evals,
* output formats,
* approval requirements,
* autonomy levels.

Without versioning, it becomes hard to know why behavior changed.

---

## Workflow

A **Workflow** is a repeatable pattern of governed AI work.

Example:

> Governed Sales/Ops Assistant

---

## Workflow Version

A **Workflow Version** is a specific version of a workflow definition.

It should identify:

* workflow ID,
* version,
* prompts,
* tools,
* policies,
* eval pack,
* memory rules,
* autonomy level,
* schema versions,
* release status.

---

## Recommended Workflow Version Shape

```json
{
  "workflow_id": "workflow_sales_ops_followup",
  "workflow_version": "0.1.0",
  "name": "Governed Sales/Ops Assistant",
  "status": "proposed",
  "agent_id": "agent_sales_ops",
  "prompt_version": "prompt_sales_ops_0.1.0",
  "policy_pack_version": "policy_basic_0.1.0",
  "tool_manifest_versions": [
    "email.create_draft@0.1.0",
    "email.send@0.1.0",
    "crm.suggest_update@0.1.0"
  ],
  "eval_pack_version": "eval_sales_ops_0.1.0",
  "autonomy_level": 1
}
```

---

## Workflow Statuses

Initial workflow statuses:

| Status       | Meaning                                 |
| ------------ | --------------------------------------- |
| `draft`      | Being designed                          |
| `proposed`   | Ready for review                        |
| `active`     | Current usable version                  |
| `deprecated` | Still available but no longer preferred |
| `retired`    | No longer allowed                       |
| `rejected`   | Considered but not accepted             |

---

## Versioning Rules

1. Every workflow change should create or update a version.
2. Prompt changes should be tracked.
3. Tool manifest changes should be tracked.
4. Policy changes should be tracked.
5. Eval pack changes should be tracked.
6. Autonomy level changes should be tracked.
7. Promotion requires proof.
8. Old versions should remain reviewable.

---

## Promotion Gates

A workflow version should not become active until relevant checks pass.

Possible gates:

* schema validation,
* policy validation,
* tool manifest validation,
* eval pass,
* evidence completeness check,
* safety review,
* architecture review,
* approval if high risk.

---

## Versioned Artifacts

A workflow version may reference:

* prompt version,
* agent version,
* tool manifest versions,
* policy pack version,
* eval pack version,
* schema versions,
* memory rule versions,
* output contract version.

---

## Workflow Change Examples

Minor change:

* improve wording of follow-up draft prompt.

Medium change:

* add CRM suggestion tool.

Major change:

* allow email send after approval.

High-risk change:

* allow bounded autonomous email send.

High-risk changes require stronger evals, policy, evidence, and approvals.

---

## MVP Versioning Scope

MVP should support simple versioning:

* workflow ID,
* workflow version,
* prompt version,
* tool manifest version,
* policy version,
* eval version if available.

Do not overbuild a full workflow registry before the golden workflow works.

---

## North Star

Workflow Versioning exists so Aegis can improve AI behavior without losing traceability, safety, or proof.
