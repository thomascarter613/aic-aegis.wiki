Hallucination, tool misuse, memory error, policy error, output quality, and more.

---

## Purpose

Failure Taxonomy standardizes how Aegis classifies failures.

---

## Failure Categories

| Category               | Meaning                                    |
| ---------------------- | ------------------------------------------ |
| Hallucination          | Output includes unsupported claim          |
| Tool Misuse            | Wrong, unsafe, or invalid tool proposal    |
| Memory Error           | Memory missing, wrong, stale, or misused   |
| Policy Error           | Policy failed, overblocked, underblocked   |
| Evidence Error         | Evidence missing or incomplete             |
| Output Quality         | Output not useful or poorly formatted      |
| Approval Error         | Approval missing, expired, or mishandled   |
| Outcome Error          | Value claim wrong, disputed, or unrecorded |
| Tenant Isolation Error | Cross-tenant access attempt                |
| Runtime Error          | Execution or orchestration failure         |

---

## Usage

Failures should be linked to:

* run,
* evidence,
* feedback,
* evals,
* work packets.

---

## North Star

A clear failure taxonomy helps Aegis learn from failure instead of hiding it.
