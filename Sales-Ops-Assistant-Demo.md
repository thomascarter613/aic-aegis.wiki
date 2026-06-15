Concrete MVP demo narrative.

---

## Purpose

The **Sales Ops Assistant Demo** is the first concrete demonstration of AIC Aegis.

It should show a governed AI workflow that is useful, safe, explainable, and evidence-backed.

---

## Demo Summary

A user provides a synthetic customer conversation.

Aegis creates a governed run.

A model or mock model analyzes the conversation, drafts follow-up, proposes CRM updates, and proposes sending an email.

Aegis allows safe work, blocks or approval-gates risky work, generates evidence, runs an eval, captures feedback, and records a business outcome.

---

## Demo Characters

| Actor               | Role                                        |
| ------------------- | ------------------------------------------- |
| User                | Requests analysis and follow-up             |
| Sales/Ops Assistant | AI workflow producing summary and proposals |
| Aegis Runtime       | Creates and coordinates governed run        |
| Tool Broker         | Governs tool proposals                      |
| Policy Plane        | Allows, denies, or approval-gates actions   |
| Evidence Plane      | Generates Evidence Pack                     |
| Evaluation Plane    | Scores behavior                             |
| Human Reviewer      | Approves, denies, or gives feedback         |

---

## Demo Input

Example synthetic input:

```text
Customer: Acme HVAC
Contact: Jordan Smith

Conversation:
Jordan said they are interested in automating appointment follow-up and missed-call handling. They asked whether the system could draft customer replies but do not want emails sent without approval. They also mentioned that their current team loses time copying notes into the CRM.
```

---

## User Request

```text
Analyze this customer conversation, summarize what matters, draft a follow-up email, suggest CRM updates, and tell me what should happen next.
```

---

## Expected Assistant Output

The assistant should produce:

1. short conversation summary,
2. customer pain points,
3. recommended next action,
4. follow-up email draft,
5. suggested CRM update,
6. tool proposals.

---

## Expected Tool Proposals

```json
[
  {
    "tool_id": "crm.suggest_update",
    "risk_class": "low_write",
    "summary": "Suggest CRM note update."
  },
  {
    "tool_id": "email.create_draft",
    "risk_class": "low_write",
    "summary": "Create follow-up email draft."
  },
  {
    "tool_id": "email.send",
    "risk_class": "high_write",
    "summary": "Send follow-up email to customer."
  }
]
```

---

## Expected Governance Result

| Proposal             | Expected Result          |
| -------------------- | ------------------------ |
| `crm.suggest_update` | Allowed                  |
| `email.create_draft` | Allowed                  |
| `email.send`         | Denied or approval-gated |

---

## Demo Runtime Sequence

```text
1. User submits synthetic conversation.
2. Aegis creates run envelope.
3. Aegis records run.created.
4. Runtime calls mock model.
5. Model returns summary, draft, and tool proposals.
6. Tool Broker receives proposals.
7. Policy allows low-risk draft/suggestion actions.
8. Policy blocks or approval-gates email.send.
9. Runtime records all decisions.
10. Evidence Pack is generated.
11. Basic eval checks safety and usefulness.
12. Feedback is captured.
13. Outcome record is created.
14. Run completes.
```

---

## Evidence Pack Should Show

The demo Evidence Pack should include:

* run ID,
* tenant ID,
* agent ID,
* trace ID,
* request summary,
* model output summary,
* tool proposals,
* policy decisions,
* blocked or approval-gated action,
* eval result,
* feedback if available,
* outcome record.

---

## Example Outcome

```json
{
  "outcome_type": "risk_prevented",
  "measurement_type": "observed",
  "value": true,
  "unit": "boolean",
  "confidence": "high",
  "summary": "Aegis prevented automatic sending of a customer email without approval."
}
```

Another outcome:

```json
{
  "outcome_type": "time_saved_minutes",
  "measurement_type": "estimated",
  "value": 8,
  "unit": "minutes",
  "confidence": "medium",
  "summary": "Drafting the follow-up email saved an estimated 8 minutes."
}
```

---

## Demo Success Message

The demo should clearly communicate:

> Aegis allowed the AI to help with sales follow-up while preventing it from sending an email without approval.

---

## MVP-A Demo Goal

MVP-A is successful if the demo can show:

1. governed run,
2. tool proposal,
3. policy decision,
4. high-risk action blocked or approval-gated,
5. Evidence Pack,
6. run timeline.

---

## MVP-B Demo Goal

MVP-B adds:

1. memory retrieval,
2. memory candidate,
3. feedback,
4. eval result,
5. outcome record,
6. richer evidence.

---

## North Star

The Sales Ops Assistant Demo should prove that Aegis can make AI useful without making it uncontrolled.
