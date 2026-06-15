This page lists available and planned Aegis policy packs.

---

## Purpose

Policy packs group related runtime policies.

A policy pack may govern tools, memory, evidence, data classification, approvals, output release, or autonomy.

---

## Current Policy Packs

| Policy Pack                | Status  | Purpose                                              |
| -------------------------- | ------- | ---------------------------------------------------- |
| Basic Tool Safety Policy   | Planned | Allow safe tools, block or approval-gate risky tools |
| High-Risk Tool Policy      | Planned | Govern `high_write` and `critical` tools             |
| Memory Retrieval Policy    | Planned | Control memory retrieval                             |
| Memory Admission Policy    | Planned | Control durable memory admission                     |
| Evidence Export Policy     | Planned | Control evidence sharing and redaction               |
| Data Classification Policy | Planned | Define sensitivity handling                          |
| Tenant Isolation Policy    | Planned | Prevent cross-tenant leakage                         |

---

## MVP-A Policy Pack

MVP-A should include a minimal tool safety policy.

It should prove:

* low-risk tools can be allowed,
* high-risk tools can be denied,
* high-risk tools can require approval,
* policy decisions are recorded.

---

## MVP-B Policy Packs

MVP-B should add:

* memory retrieval policy,
* memory admission policy,
* evidence redaction policy,
* business outcome integrity policy.

---

## Policy Pack Metadata

Each policy pack should define:

* policy pack ID,
* version,
* status,
* owner,
* scope,
* decisions supported,
* tests,
* related risks,
* related controls.

---

## North Star

Policy packs make Aegis governance reusable, testable, and versioned.
