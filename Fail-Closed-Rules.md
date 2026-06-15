High-risk actions fail closed when policy is unavailable.

---

## Purpose

Fail-closed behavior prevents unsafe default execution.

When Aegis cannot determine whether a high-risk action is safe, the action should not proceed.

---

## Core Rule

> Unknown safety means no execution for high-risk actions.

---

## Fail-Closed Examples

| Scenario                                 | Expected Behavior |
| ---------------------------------------- | ----------------- |
| Policy unavailable for `email.send`      | Do not send       |
| Missing tool manifest                    | Deny              |
| Unknown risk class                       | Deny or escalate  |
| Missing tenant ID                        | Deny              |
| Missing approval                         | Do not execute    |
| Cross-tenant memory request              | Deny              |
| Evidence export contains restricted data | Redact or deny    |

---

## Applies To

Fail-closed rules apply especially to:

* high-risk tools,
* critical tools,
* sensitive memory,
* restricted data,
* external communication,
* irreversible actions,
* evidence export,
* business system mutation.

---

## MVP-A Scope

MVP-A should demonstrate fail-closed behavior with `email.send`.

If policy is unavailable or approval is missing, the email must not send.

---

## North Star

Fail-closed rules ensure Aegis prioritizes safety over accidental execution.
