Why Aegis should not start as many microservices.

---

## Purpose

This page explains why Aegis should begin as a modular monolith or modular local-first system rather than a large set of microservices.

The goal is to preserve architectural boundaries without creating unnecessary distributed-system complexity too early.

---

## Core Position

Aegis should start as:

> a modular local-first system with clear logical boundaries.

It should not start as:

> a large distributed microservice system.

---

## Why Not Microservices First

Microservices introduce complexity:

* network calls,
* distributed tracing,
* service discovery,
* deployment orchestration,
* versioning across services,
* cross-service transactions,
* distributed failures,
* local development burden,
* infrastructure cost,
* CI/CD complexity,
* operational overhead.

Aegis does not need that complexity before the core control loop is proven.

---

## What Aegis Needs First

Aegis first needs clarity around:

* run envelope,
* run events,
* tool proposals,
* Tool Broker,
* policy decisions,
* evidence generation,
* evals,
* feedback,
* outcomes,
* memory admission.

These are domain and product questions before they are infrastructure-scaling questions.

---

## Modular Does Not Mean Messy

A modular monolith should still have strong boundaries.

Possible module structure:

```text
packages/core/
  runtime/
  memory/
  tools/
  policy/
  evidence/
  evals/
  feedback/
  outcomes/
  identity/
  shared/
```

Each module should have:

* clear ownership,
* explicit public API,
* tests,
* domain models,
* application use cases,
* events,
* ports.

---

## Logical Boundaries First

Aegis should define logical service boundaries before physical service boundaries.

Logical contexts include:

* Runtime Context,
* Memory Context,
* Tool Governance Context,
* Policy Context,
* Evidence Context,
* Evaluation Context,
* Feedback Context,
* Outcome Context,
* Identity/Tenant Context,
* Integration Context.

Physical splitting can come later.

---

## When to Split Services Later

A module may become a service later when there is a real reason.

Valid reasons include:

* independent scaling needs,
* independent deployment needs,
* security boundary needs,
* team ownership needs,
* workload isolation,
* reliability isolation,
* data residency requirements,
* long-running job separation,
* external customer deployment needs.

Do not split because it looks enterprise.

---

## MVP Recommended Physical Split

MVP may use only:

1. `aegis-api`,
2. `aegis-worker`,
3. PostgreSQL,
4. Redis if needed,
5. policy adapter,
6. local demo console.

This is enough to prove runtime, tool governance, policy, evidence, evals, feedback, and outcomes.

---

## Benefits of Modular Monolith First

| Benefit                     | Why It Matters                                   |
| --------------------------- | ------------------------------------------------ |
| Faster development          | Less infrastructure overhead                     |
| Easier debugging            | One local system to inspect                      |
| Stronger domain modeling    | Focus remains on product rules                   |
| Easier refactoring          | Boundaries can evolve before network APIs harden |
| Lower cost                  | Local-first MVP remains lightweight              |
| Better for solo development | Reduces operational burden                       |
| Better for AI coding agents | Smaller surface area and clearer context         |

---

## Risks to Avoid

A modular monolith can become messy if boundaries are ignored.

Avoid:

* circular dependencies,
* shared global state,
* infrastructure leaking into domain modules,
* modules reaching into each other’s internals,
* database schema chaos,
* no tests,
* unclear ownership.

Modular monolith does not mean architecture-free.

---

## Fitness Checks

1. Modules have clear ownership.
2. Domain core has no infrastructure imports.
3. Cross-module access uses explicit interfaces.
4. Tool execution still goes through Tool Broker.
5. Memory still goes through Memory Admission Gate.
6. Policy decisions are recorded.
7. Evidence is generated.
8. Tests can run locally.

---

## North Star

Start simple enough to build.

Design clean enough to evolve.
