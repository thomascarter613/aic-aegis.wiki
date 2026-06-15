Aegis should use policy-as-code so runtime rules are executable, testable, versioned, and reviewable.

---

## Core Position

Policy should not exist only in:

* prompts,
* documents,
* comments,
* tribal knowledge,
* manual review.

Policy must execute during AI work.

---

## OPA/Rego First

Aegis may use OPA/Rego as the first real policy-as-code implementation.

OPA/Rego is useful because it supports:

* declarative policy,
* testing,
* versioning,
* structured decisions,
* local execution,
* service-based execution later.

---

## Adapter Neutrality

Aegis should preserve adapter neutrality.

The domain core should not depend on OPA/Rego internals.

Correct boundary:

```text
Aegis Application
  -> PolicyDecisionPort
  -> OPA/Rego Adapter
```

---

## MVP Strategy

MVP-A may start with a mock policy adapter.

MVP-A or MVP-B may add OPA/Rego if useful.

The policy model should remain stable either way.

---

## Policy Versioning

Policies should be versioned.

Policy decision records should include:

* policy ID,
* policy version,
* decision,
* reason,
* input reference or hash,
* timestamp.

---

## North Star

Policy-as-code turns safety from a promise into executable system behavior.
