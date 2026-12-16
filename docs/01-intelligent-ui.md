# Intelligent UI for pyx-be-skeleton

## 1. Purpose

This document defines a staged approach for adding an Intelligent UI experience around `pyx-be-skeleton`. The goal is to let people and, later, AI-assisted workflows discover backend capabilities, understand their inputs and outputs, and execute approved operations without hard-coding a separate screen for every backend operation.

The proposed companion application is named **pyx-console**. It is a separate frontend application and must not become part of the backend's domain or application logic.

> Status: architectural proposal based on the design discussion. The current backend source has not yet been audited against these requirements; endpoint names and capability examples below are illustrative.

## 2. What “Intelligent UI” means here

The term covers three maturity levels:

1. **Dynamic UI** — discover available capabilities and generate forms, controls and result views from machine-readable metadata.
2. **Context-aware UI** — understand service relationships, execution state and dependencies; guide the user toward relevant next actions.
3. **AI-assisted UI** — allow a user to describe an objective in natural language; an assistant proposes a plan using approved backend capabilities and requests confirmation before consequential actions.

The recommended implementation order is 1, then 2, then 3. Dynamic UI is useful without an LLM and provides a deterministic foundation for later AI features.

## 3. Architectural principles

- **Backend remains authoritative.** The backend owns business rules, validation, authorization and execution.
- **Capability metadata is a contract.** The frontend renders declared capabilities; it does not infer private backend behavior.
- **Separate presentation from execution.** UI components call a client/adapter; adapters call supported backend interfaces.
- **No implicit privilege escalation.** AI-generated plans run under the user's permissions and policy constraints.
- **Human confirmation for consequential actions.** Destructive, external, costly or otherwise high-impact operations require explicit confirmation.
- **Traceability.** Every invocation should have a correlation/execution ID, timestamp, actor, selected capability, outcome and safe diagnostic details.
- **Graceful degradation.** The console remains usable as a conventional service explorer if AI features are disabled or unavailable.

## 4. Capability description model

Expose a discoverable catalogue of capabilities. Each capability should have, at minimum:

- stable identifier and version;
- human-readable name and description;
- input schema (preferably JSON Schema);
- output description/schema where practical;
- required permissions/scopes;
- risk classification and confirmation policy;
- execution mode and timeout expectations;
- links to related capabilities or resources, if applicable.

Illustrative capability descriptor (not a claim about an existing endpoint):

```json
{
  "name": "execute_task",
  "version": "1.0",
  "description": "Execute a backend task",
  "input_schema": {
    "type": "object",
    "properties": {
      "task_id": {"type": "string"},
      "parameters": {"type": "object"}
    },
    "required": ["task_id"]
  },
  "risk": "moderate",
  "requires_confirmation": true
}
```

The exact schema format and discovery transport should be standardized in the backend before the UI renderer is implemented. JSON Schema is a practical candidate because it is language-neutral and has broad tooling support.

## 5. Runtime interaction flow

1. pyx-console connects to a configured backend instance.
2. It authenticates and obtains the caller's permitted capability catalogue.
3. The capability explorer displays operations and their metadata.
4. A schema-driven renderer builds suitable controls and validates user input client-side.
5. The backend performs authoritative validation and authorization.
6. The console displays structured output, errors and execution state.
7. The execution record is available for inspection and audit.

Client-side validation improves usability; it must never replace server-side validation.

## 6. AI-assisted interaction

An AI assistant may translate a natural-language request into a proposed sequence of capability invocations. The safe pattern is:

1. Interpret the request and identify candidate capabilities.
2. Check the user's available permissions and required inputs.
3. Produce a structured execution plan with arguments and expected effects.
4. Explain the plan and identify operations requiring confirmation.
5. Obtain explicit approval where policy requires it.
6. Invoke only allow-listed capabilities through the normal backend authorization path.
7. Report results and link them to execution traces.

The model must not receive unrestricted shell, database or infrastructure access merely because it can call tools. Tool selection, argument validation, rate limits, timeouts, idempotency and audit logging belong in deterministic application code.

## 7. Suggested pyx-console features

- Backend connection/profile management.
- Overview of backend health and registered applications.
- Application and service explorer.
- Capability and schema inspector.
- Generic operation execution form.
- JSON request/response viewer.
- Execution history and trace details.
- MCP explorer for tools, resources and prompts, where exposed by the backend.
- Optional natural-language assistant and plan approval view.

## 8. Suggested implementation stages

### Stage A — deterministic discovery and execution

Define the capability descriptor and discovery contract; implement a generic catalogue, form renderer and result viewer. Add authentication, authorization feedback and execution tracing.

### Stage B — context and workflows

Represent relationships between capabilities, resources and executions. Add workflow context, related-action suggestions and real-time status updates where the backend supports them.

### Stage C — AI assistance

Add natural-language intent interpretation, plan generation, explicit approvals and controlled invocation. Keep AI optional and independently configurable.

## 9. Acceptance criteria

- A newly registered capability can appear in the console without a bespoke page, provided it follows the agreed metadata contract.
- The console renders supported JSON Schema types and clearly reports unsupported schema constructs.
- Invalid or unauthorized calls are rejected by the backend and displayed intelligibly.
- High-impact actions cannot execute without the required confirmation.
- Each invocation can be correlated with a backend execution record.
- AI features can be disabled without breaking ordinary console functionality.

## 10. Open design questions

- Which existing backend registry or service abstraction should publish capability metadata?
- Is JSON Schema already used in the codebase, and which draft/version should be standardized?
- What authentication mechanism and permission model does the backend currently expose?
- Which operations need synchronous responses versus background execution?
- Which execution events can be streamed to the console?

These questions should be resolved by inspecting the current repository and mapping its actual modules before implementation.
