Tenants, users, agents, workflows, runs, tools, policies, evidence.

---

## Purpose

The Core Entity Model defines the main objects in Aegis.

---

## Core Entities

| Entity          | Meaning                            |
| --------------- | ---------------------------------- |
| Tenant          | Organization or ownership boundary |
| User            | Human actor                        |
| Agent           | AI or workflow actor               |
| Workflow        | Repeatable governed process        |
| Run             | Single governed execution          |
| Run Event       | Thing that happened during run     |
| Tool            | External or internal capability    |
| Policy          | Runtime rule                       |
| Policy Decision | Result of policy evaluation        |
| Approval        | Human/system decision              |
| Memory          | Governed durable memory            |
| Evidence Pack   | Proof of run behavior              |
| Eval            | Test of behavior                   |
| Feedback        | Human/system judgment              |
| Outcome         | Business value record              |

---

## Relationship Summary

```text
Tenant
  -> Users
  -> Agents
  -> Workflows
  -> Runs
  -> Events / Tools / Policy / Evidence / Evals / Feedback / Outcomes
```

---

## North Star

The Core Entity Model gives Aegis a stable domain language.
