Local-first MVP and future cloud-native path for **AIC Aegis**.

---

## Purpose

This page defines how Aegis should be deployed over time.

The MVP should be local-first.

Future versions should be cloud-native-capable.

Aegis should avoid premature deployment complexity while preserving a path toward production readiness.

---

## Deployment Doctrine

Aegis deployment should follow these principles:

1. local-first for MVP,
2. container-friendly,
3. API-first,
4. worker-capable,
5. Postgres-centered,
6. policy-adapter-based,
7. observable,
8. cloud-native-capable,
9. not prematurely microservice-heavy.

---

## MVP Deployment Shape

Recommended MVP deployment:

```text
aegis-api
  HTTP/API boundary
  auth placeholder
  tenant context
  command/query routes

aegis-worker
  runtime jobs
  tool execution jobs
  evidence generation
  eval jobs
  feedback/outcome processing

postgres + pgvector
  source of truth
  semantic retrieval support

redis
  queues/cache/locks where needed

opa or mock-policy
  first policy decision adapter

otel collector later
  traces/logs/metrics pipeline
```

---

## Local-First Development

MVP local development should support:

* clone repo,
* copy `.env.example`,
* run doctor script,
* start local services,
* run demo workflow,
* inspect run timeline,
* inspect Evidence Pack.

Example target flow:

```bash
cp .env.example .env
bash scripts/doctor.sh
bash scripts/dev.sh
```

---

## Local Services

Recommended local services:

| Service                 | Purpose                    |
| ----------------------- | -------------------------- |
| Aegis API               | Main API                   |
| Aegis Worker            | Async jobs                 |
| PostgreSQL              | Canonical truth store      |
| pgvector                | Semantic retrieval support |
| Redis                   | Queue/cache/lock support   |
| OPA or Mock Policy      | Policy decision adapter    |
| OpenTelemetry Collector | Later observability        |
| Demo Console            | Local workflow demo        |

---

## MVP Cloud Avoidance

The MVP should not require:

* Kubernetes,
* managed cloud database,
* managed queue,
* hosted policy engine,
* hosted observability,
* object storage,
* multi-region networking,
* production-grade autoscaling.

These may come later.

The first product proof should run locally.

---

## Container Strategy

Aegis should be container-friendly.

Recommended approach:

* Docker Compose for local services,
* Dockerfiles for API and worker,
* health checks,
* environment-based config,
* synthetic seed data,
* reproducible local demo.

---

## Future Cloud-Native Shape

Future cloud deployment may include:

```text
Ingress / API Gateway
        |
        v
Aegis API
        |
        +--> Aegis Worker Pool
        +--> Postgres / pgvector
        +--> Redis / Queue
        +--> Policy Service
        +--> Object Storage
        +--> Telemetry Pipeline
        +--> Admin UI
```

---

## Production Concerns Later

Future production deployment should address:

* authentication,
* tenant isolation,
* authorization,
* secret management,
* network boundaries,
* audit retention,
* backup and restore,
* observability,
* scaling,
* CI/CD,
* incident response,
* security hardening.

---

## Deployment Environments

Potential environments:

| Environment | Purpose              |
| ----------- | -------------------- |
| Local       | Development and demo |
| Test        | Automated tests      |
| Preview     | PR validation        |
| Staging     | Release validation   |
| Production  | Hosted use later     |

MVP may only need local and test.

---

## Deployment Fitness Checks

1. MVP can run locally.
2. Demo uses synthetic data.
3. Mock providers work without external accounts.
4. API and worker can be started consistently.
5. Database migrations are reproducible.
6. Evidence generation works locally.
7. High-risk tool demo does not require real external send.
8. Future cloud deployment is not blocked by design.

---

## North Star

Deployment should support the product goal, not distract from it.

Prove the control loop locally first.

Scale later.
