Policy architecture defines how Aegis makes runtime decisions about what AI workflows may see, remember, propose, execute, release, export, or claim.

Aegis policy is not merely advisory. It must be executable, recorded, and enforceable.

---

## Core Concept

Aegis policy architecture uses two major concepts:

| Concept                  | Meaning                                                    |
| ------------------------ | ---------------------------------------------------------- |
| Policy Enforcement Point | The place in the system where policy is enforced           |
| Policy Decision Point    | The component that evaluates policy and returns a decision |

---

## Policy Enforcement Points

Policy Enforcement Points may exist at:

* gateway entry,
* runtime orchestration,
* memory retrieval,
* prompt/context assembly,
* model call,
* tool proposal,
* tool execution,
* output release,
* evidence export,
* memory admission,
* business outcome recording.

---

## Policy Decision Points

A Policy Decision Point evaluates a request and returns a decision such as:

* `allow`,
* `deny`,
* `require_approval`,
* `sanitize`,
* `redact`,
* `escalate`,
* `defer`.

For MVP, this may be a mock policy adapter or OPA/Rego adapter.

---

## Architecture Rule

The domain core should understand policy decisions.

It should not depend directly on OPA internals, Rego files, vendor SDKs, or specific policy engine implementation details.

---

## MVP Scope

MVP-A should include:

1. policy decision interface,
2. tool policy checkpoint,
3. high-risk action denial or approval gate,
4. policy decision record,
5. Evidence Pack policy references.

---

## North Star

Policy Architecture exists to make safety executable, inspectable, and enforceable at runtime.
