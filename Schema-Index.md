List of canonical schemas.

---

## Purpose

The Schema Index lists the canonical data structures used by Aegis.

---

## Core Schemas

| Schema           | Purpose                                   |
| ---------------- | ----------------------------------------- |
| Run Schema       | Governed run and envelope                 |
| Run Event Schema | Runtime event records                     |
| Memory Schema    | Memory records and candidates             |
| Tool Schema      | Tool manifests, proposals, calls, results |
| Policy Schema    | Policy decisions and metadata             |
| Approval Schema  | Approval requests and decisions           |
| Evidence Schema  | Evidence Pack                             |
| Eval Schema      | Eval cases, packs, runs, results          |
| Feedback Schema  | Feedback records                          |
| Outcome Schema   | Business outcome records                  |

---

## Schema Rules

1. Schemas should be versioned.
2. Breaking changes require version updates.
3. Schemas should preserve tenant scope.
4. Evidence should reference schema versions.
5. Implementation should validate important schemas.

---

## North Star

Schemas make Aegis behavior explicit and testable.
