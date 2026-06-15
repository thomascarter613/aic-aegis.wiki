MCP as an adapter, not the domain core.

---

## Purpose

This page defines how Aegis should think about the **Model Context Protocol**.

Aegis may support MCP as an integration layer.

But MCP should not define the Aegis domain core.

---

## Core Principle

> MCP is an adapter strategy, not the Aegis architecture.

Aegis should be able to integrate with MCP-compatible tools and servers without making MCP the center of the domain model.

---

## Why This Matters

MCP can be useful for connecting models to tools and context.

But Aegis has its own core domain concepts:

* Run,
* Run Envelope,
* Tool Proposal,
* Tool Broker,
* Tool Manifest,
* Policy Decision,
* Approval Request,
* Evidence Pack,
* Memory Candidate,
* Business Outcome.

These should not be replaced by MCP-specific objects.

---

## Correct Relationship

Correct:

```text id="mbgizk"
Aegis Domain
  -> Application Ports
  -> MCP Adapter
  -> MCP Server / Tool
```

Incorrect:

```text id="jm3jg6"
Aegis Domain
  -> MCP SDK types everywhere
```

---

## MCP Adapter Responsibilities

An MCP adapter may:

* discover MCP tools,
* translate MCP tool descriptions into Aegis Tool Manifests,
* execute approved MCP tool calls,
* map MCP results into Aegis Tool Results,
* apply Aegis result filtering,
* record tool events,
* link evidence.

---

## What MCP Must Not Bypass

MCP must not bypass:

* Tool Broker,
* policy decisions,
* approval gates,
* tenant scope,
* risk classification,
* evidence generation,
* result filtering,
* memory admission.

MCP tools are still tools.

They must be governed.

---

## MCP Tool Manifest Mapping

An MCP tool may be mapped into an Aegis Tool Manifest.

Aegis still needs:

* `tool_id`,
* description,
* input schema,
* output schema,
* risk class,
* permissions,
* policy requirements,
* approval requirements,
* result filtering rules,
* evidence fields.

If MCP metadata is insufficient, Aegis must add governance metadata.

---

## MCP Execution Flow

```text id="qo17iy"
model proposes tool
  -> Aegis Tool Proposal
  -> Tool Broker
  -> Aegis policy decision
  -> approval if needed
  -> MCP Adapter executes approved call
  -> MCP result returned
  -> Aegis filters result
  -> events recorded
  -> evidence updated
```

---

## MCP and Memory

MCP may expose context resources.

Aegis should not treat MCP context as admitted durable memory automatically.

If MCP-provided context should become memory, it must become a Memory Candidate and pass through the Memory Admission Gate.

---

## MCP and Policy

Policy must apply before sensitive MCP tool execution.

The policy engine should receive Aegis-level context:

* tenant,
* run,
* agent,
* tool,
* risk class,
* requested action,
* data classification,
* proposed input,
* approval state.

Do not rely on MCP alone for policy enforcement.

---

## MVP Position

MCP is not required for MVP-A.

MVP-A should use synthetic tools first.

MCP can be considered later after:

1. Tool Broker exists,
2. Tool Manifest Schema exists,
3. policy decision model exists,
4. Evidence Pack exists,
5. result filtering exists,
6. high-risk tool policy exists.

---

## Future MCP Use Cases

Future Aegis may use MCP for:

* connecting to local developer tools,
* connecting to document systems,
* connecting to internal business tools,
* exposing Aegis-managed tools,
* bridging external agent ecosystems,
* integrating with model clients.

---

## Fitness Checks

MCP Adapter Strategy is healthy when:

1. MCP does not define the domain core,
2. MCP tools map to Aegis manifests,
3. MCP calls pass through Tool Broker,
4. MCP calls receive policy decisions,
5. high-risk MCP tools require approval or denial,
6. MCP results are filtered,
7. MCP activity appears in evidence.

---

## North Star

MCP can help Aegis connect to tools, but Aegis must remain the control plane that governs tool use.
