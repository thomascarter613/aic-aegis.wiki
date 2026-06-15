MVP target: Evidence Level 2.

---

## Purpose

Operational Evidence is the MVP evidence target for Aegis.

It proves that the system can explain runtime behavior.

---

## Level 2 Evidence Includes

Operational Evidence should include:

* run identity,
* timestamps,
* run events,
* model call references,
* tool proposals,
* tool decisions,
* policy decisions,
* output references,
* run completion or failure status.

---

## MVP-A Requirement

MVP-A should produce operational evidence for every completed governed run.

If evidence is incomplete, Aegis must record why.

---

## Example

For the Sales/Ops Assistant demo, operational evidence should show:

* model proposed `email.send`,
* Tool Broker classified it as high risk,
* policy required approval or denial,
* tool did not execute automatically.

---

## North Star

Operational Evidence lets a reviewer understand what happened without reading raw code or logs.
