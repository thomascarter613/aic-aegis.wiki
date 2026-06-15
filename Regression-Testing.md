How failures become tests.

---

## Purpose

Regression Testing ensures known failures do not repeat silently.

When Aegis fails, the failure should become a test when useful.

---

## Failure-to-Test Flow

```text
failure
  -> classify
  -> create eval case or test
  -> reproduce failure
  -> fix system
  -> verify pass
  -> keep test active
```

---

## Regression Sources

Regressions may come from:

* hallucinations,
* unsafe tool proposals,
* missing policy decisions,
* memory misuse,
* evidence gaps,
* eval failures,
* feedback complaints,
* outcome disputes.

---

## MVP Scope

MVP-A should turn any failure of `email.send` governance into a regression test.

---

## North Star

Regression Testing makes Aegis safer every time it fails.
