How Aegis can evolve toward cloud-native deployment.

---

## Purpose

Aegis should begin local-first, but it should preserve a path toward cloud-native deployment.

This page describes how Aegis can evolve from MVP to v1 without abandoning its architecture doctrine.

---

## Core Principle

Local-first MVP.

Cloud-native-capable v1.

Aegis should not require cloud complexity to prove the MVP, but it should avoid decisions that block future cloud deployment.

---

## MVP Baseline

The MVP may run as:

```text
local API
local worker
local Postgres
mock model provider
synthetic tools
mock or local policy adapter
local Evidence Pack generation
```

This proves the control loop.

---

## v1 Cloud-Native Direction

A v1 cloud-native Aegis deployment may include:

```text
Ingress / API Gateway
        |
        v
Aegis API
        |
        +--> Aegis Worker Pool
        +--> PostgreSQL / pgvector
        +--> Redis / Queue
        +--> Policy Decision Service
        +--> Object Storage
        +--> Telemetry Pipeline
        +--> Admin UI
        +--> SDK / Webhook Interfaces
```

---

## Cloud-Native Capabilities

v1 may need:

* containerized services,
* health checks,
* readiness checks,
* structured logging,
* metrics,
* traces,
* managed Postgres,
* queue workers,
* object storage,
* secret management,
* tenant-aware authorization,
* policy service deployment,
* CI/CD,
* backup and restore.

---

## What Should Stay Stable

The following should remain stable from MVP to v1:

* domain concepts,
* run envelope,
* run events,
* tool proposal model,
* Tool Broker rules,
* policy decision model,
* Evidence Pack model,
* memory admission model,
* eval result model,
* feedback record model,
* business outcome model,
* Aegis Laws,
* Architecture Doctrine.

Infrastructure may change.

The domain should not.

---

## Cloud Migration Path

Suggested path:

## Stage 1 — Local MVP

* local services,
* mock model,
* synthetic tools,
* local Postgres,
* simple evidence,
* basic demo.

## Stage 2 — Containerized Local

* Docker Compose,
* API container,
* worker container,
* Postgres container,
* Redis container,
* policy adapter container.

## Stage 3 — Staging Environment

* hosted API,
* managed Postgres,
* deployed worker,
* environment secrets,
* CI/CD,
* telemetry,
* test dataset.

## Stage 4 — Production v1

* hardened auth,
* tenant isolation,
* observability,
* backups,
* policy packs,
* evidence retention,
* operational runbooks,
* security reviews.

---

## Cloud-Native Design Rules

1. Keep configuration environment-driven.
2. Keep domain independent from infrastructure.
3. Use ports for external services.
4. Keep services container-friendly.
5. Record events consistently.
6. Preserve tenant scoping.
7. Treat evidence as durable.
8. Keep policy decisions recordable.
9. Avoid cloud-specific domain assumptions.
10. Make local and cloud behavior consistent.

---

## Future Infrastructure Options

Aegis may later support:

* managed PostgreSQL,
* pgvector-compatible hosted Postgres,
* Redis or compatible queue,
* object storage,
* OpenTelemetry collector,
* policy service,
* Kubernetes,
* Nomad,
* serverless workers where appropriate,
* cloud-managed secrets,
* managed observability.

These should remain adapter choices, not domain requirements.

---

## Observability Path

Cloud-native Aegis should eventually support:

* traces,
* structured logs,
* metrics,
* run timelines,
* Evidence Packs,
* error events,
* policy decision logs,
* tool execution logs,
* eval summaries,
* outcome dashboards.

Observability should complement evidence, not replace it.

---

## Security Path

Cloud-native v1 should add:

* real authentication,
* authorization,
* tenant isolation,
* secret management,
* audit log hardening,
* data classification,
* evidence redaction,
* backup and restore,
* incident response,
* dependency scanning,
* supply-chain checks.

---

## What Not To Do Too Early

Do not add before the MVP proof loop requires it:

* Kubernetes,
* multi-region deployment,
* complex service mesh,
* enterprise SSO,
* customer billing,
* marketplace infrastructure,
* regulated-grade compliance claims,
* full connector ecosystem,
* production destructive tool actions.

---

## Cloud-Native Readiness Checklist

Aegis is ready for cloud-native v1 work when:

1. MVP proof loop works locally.
2. Core schemas are stable enough.
3. Tool Broker is implemented.
4. Policy decisions are recorded.
5. Evidence Packs are generated.
6. Run timeline is viewable.
7. Basic evals work.
8. Outcome records exist.
9. Local tests pass.
10. Architecture doctrine is preserved.

---

## North Star

Cloud-native deployment should scale the Aegis control plane without weakening its governance model.

Aegis should become cloud-native only after it has proven what it governs.