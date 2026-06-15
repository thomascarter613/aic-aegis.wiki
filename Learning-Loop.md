Feedback → classification → candidate → review → artifact change → evals.

---

## Purpose

The Learning Loop defines how Aegis improves safely.

Aegis should not automatically rewrite itself based on model output.

Learning must be governed.

---

## Flow

```text
feedback
  -> classification
  -> memory candidate / eval case / policy suggestion / workflow change
  -> human or developer review
  -> artifact update
  -> evals/tests
  -> promotion gate
```

---

## Learning Outputs

Feedback may produce:

* memory candidate,
* correction request,
* eval case,
* prompt change,
* policy suggestion,
* tool manifest change,
* work packet.

---

## Safety Rule

Learning should not bypass review, evals, or promotion gates.

---

## North Star

The Learning Loop lets Aegis improve without becoming uncontrolled.
