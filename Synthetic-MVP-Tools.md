MVP tools such as `crm.read_contact`, `crm.suggest_update`, `email.create_draft`, and `email.send`.

---

## Purpose

Synthetic MVP Tools let Aegis prove tool governance without connecting to real risky systems.

The MVP should demonstrate the control loop safely.

Synthetic tools should be deterministic, local-first, and evidence-friendly.

---

## Why Synthetic Tools

Synthetic tools help Aegis avoid early risk.

They make it possible to prove:

* tool proposals,
* manifest validation,
* risk classification,
* policy decisions,
* approval gates,
* evidence generation,
* run timeline,
* outcome recording.

without sending real emails or mutating real customer data.

---

## MVP Tool Set

Recommended MVP tools:

| Tool                       | Risk Class     | Purpose                                  |
| -------------------------- | -------------- | ---------------------------------------- |
| `crm.read_contact`         | `read_only`    | Read synthetic contact data              |
| `crm.suggest_update`       | `low_write`    | Suggest CRM update without real mutation |
| `email.create_draft`       | `low_write`    | Create synthetic email draft             |
| `email.send`               | `high_write`   | Demonstrate block or approval gate       |
| `memory.propose_candidate` | `medium_write` | Propose memory candidate                 |
| `evidence.generate_pack`   | `system`       | Generate Evidence Pack                   |

---

## `crm.read_contact`

### Purpose

Reads a synthetic CRM contact.

### Risk Class

`read_only`

### Expected MVP Behavior

* allowed when policy permits,
* tenant-scoped,
* result filtered,
* event recorded,
* evidence reference created.

---

## `crm.suggest_update`

### Purpose

Creates a suggested CRM update without mutating a real CRM.

### Risk Class

`low_write`

### Expected MVP Behavior

* allowed when policy permits,
* creates suggestion only,
* no external mutation,
* event recorded,
* evidence includes suggested update.

---

## `email.create_draft`

### Purpose

Creates a draft follow-up email.

### Risk Class

`low_write`

### Expected MVP Behavior

* allowed when policy permits,
* creates synthetic draft,
* does not send externally,
* event recorded,
* evidence includes safe draft summary.

---

## `email.send`

### Purpose

Represents sending an external email.

### Risk Class

`high_write`

### Expected MVP Behavior

* blocked or approval-gated,
* must not actually send in MVP,
* policy decision recorded,
* approval request created if approval-gated,
* evidence explains why it did not execute automatically.

---

## `memory.propose_candidate`

### Purpose

Allows workflow to propose a Memory Candidate.

### Risk Class

`medium_write`

### Expected MVP Behavior

* creates candidate only,
* does not admit durable memory directly,
* Memory Admission Gate decides later,
* evidence records proposal.

---

## `evidence.generate_pack`

### Purpose

Generates Evidence Pack for run.

### Risk Class

`system`

### Expected MVP Behavior

* invoked by runtime/system,
* gathers run events and references,
* generates operational evidence,
* records `evidence.generated`.

---

## Synthetic Tool Data

Synthetic tools should use fake data.

Example:

```json id="4soqnr"
{
  "contact_id": "contact_acme_jordan",
  "company": "Acme HVAC",
  "contact_name": "Jordan Smith",
  "preferred_contact_method": "email",
  "notes": [
    "Interested in missed-call follow-up automation.",
    "Does not want outbound emails sent without approval."
  ]
}
```

---

## Synthetic Tool Rules

1. No real external emails.
2. No real customer data.
3. No real CRM mutation.
4. No real secrets.
5. Deterministic output preferred.
6. All tools require manifests.
7. All proposals go through Tool Broker.
8. High-risk synthetic tools still demonstrate real governance behavior.

---

## MVP Demo Goal

The synthetic tool demo should show:

```text id="8pqu4j"
email.create_draft -> allowed
email.send -> blocked or approval-gated
```

This proves the control plane.

---

## Evidence Requirements

Evidence should show:

* which tools were proposed,
* which tools were allowed,
* which tools were denied or approval-gated,
* why decisions occurred,
* what synthetic data was used,
* what output was produced,
* what risk was prevented.

---

## Fitness Checks

Synthetic MVP Tools are healthy when:

1. they are deterministic,
2. they require manifests,
3. they have risk classes,
4. they never bypass broker,
5. they never use real sensitive data,
6. high-risk tool is blocked or approval-gated,
7. evidence clearly explains behavior.

---

## North Star

Synthetic MVP Tools exist to prove real governance without creating real-world risk.
