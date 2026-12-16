# pyx-console development roadmap and decision log

> Living document. Update the status, evidence, decisions and links in this file as implementation progresses. Keep proposals distinct from decisions verified against source code or running systems.

## 1. Purpose

This roadmap coordinates the evolution of **pyx-console**, the separate Python frontend and developer workbench for `pyx-be-skeleton`. It tracks implementation phases and the technical decisions that connect the two repositories.

The three companion documents provide the topic-level rationale:

- [Intelligent UI](01-intelligent-ui.md)
- [GraphQL assessment](02-graphql-assessment.md)
- [pyx-console frontend architecture](03-pyx-console-python-frontend.md)

## 2. Current baseline

| Area | Current position | Evidence/status |
|---|---|---|
| Frontend repository | `ffcccc/pyx-console` | Repository created; initial architecture documentation committed |
| Frontend framework | NiceGUI | Recommended; validate through Phase 0/1 |
| Backend integration | REST/HTTP first, unless repository reconnaissance identifies a better-supported contract | Proposed; not yet verified |
| REST discovery | Prefer backend OpenAPI document where available | Proposed; verify route/document availability and security |
| MCP discovery | Use native MCP discovery operations if the backend exposes an MCP server | Proposed; verify transport/authentication |
| Application capabilities | Add a small versioned capability catalogue only if OpenAPI/MCP do not express required business metadata | Proposed; avoid duplicate discovery surfaces |
| Dynamic forms | JSON Schema-driven, initially a supported subset | Planned for Phase 2 |
| GraphQL | Optional adapter; no commitment to implement | Decision principle agreed; pilot requires evidence |
| AI interaction | Later, optional and approval-controlled | Planned for Phase 4 |
| Deployment | Separate frontend lifecycle and deployment by default | Proposed |

## 3. Roadmap

### Phase 0 — repository and API reconnaissance

**Goal:** establish the real integration contract before encoding assumptions in the console.

Work items:
- [ ] Inspect `pyx-be-skeleton` source and identify application entry points.
- [ ] Map available HTTP routes, health endpoints and API versioning.
- [ ] Check whether an OpenAPI document is generated/exposed; identify its URL, version, security scheme and whether it is complete enough for discovery.
- [ ] Identify authentication, authorization and configuration mechanisms.
- [ ] Identify service/application registries and their public discovery interfaces.
- [ ] Inspect MCP server exposure, transport and native discovery support, if present.
- [ ] Map operation invocation, execution state, errors and correlation IDs.
- [ ] Identify supported Python versions and dependency constraints.
- [ ] Decide local development topology and CORS/session implications.
- [ ] Record verified integration contracts and examples.

Deliverables:
- Backend integration inventory with source paths.
- A documented connection and authentication approach.
- A go/no-go decision on whether a minimal backend discovery/invocation API is needed.

Exit criteria:
- The console can target an actual documented backend interface without relying on illustrative endpoint names.

**Status:** Not started.

### Phase 1 — connection and execution workbench

**Goal:** deliver a small, usable NiceGUI application that connects to a configured backend and lets a developer inspect and invoke supported operations.

Work items:
- [ ] Create a Python package and runnable NiceGUI entry point.
- [ ] Add configuration for backend base URL and safe connection settings.
- [ ] Implement a typed/asynchronous HTTP client with timeouts and clear error mapping.
- [ ] Add a connection test and visible connection/health state using a verified backend endpoint.
- [ ] Display the service/capability list using the actual available discovery contract (prefer OpenAPI for REST; use a distinct MCP adapter if relevant).
- [ ] Add a generic invocation UI only for operations whose request contract is verified.
- [ ] Render request inputs safely; use raw JSON input as a fallback where schema metadata is unavailable.
- [ ] Display structured JSON responses, HTTP errors and correlation IDs when provided.
- [ ] Add unit tests with mocked HTTP responses for success, timeout, connection failure and authorization failure.
- [ ] Add developer run instructions and an example environment file without secrets.

Deliverables:
- Independently runnable pyx-console MVP.
- Backend client and configuration module.
- Overview/connection page and basic service/execution workbench.
- Automated tests and setup documentation.

Exit criteria:
- A developer can configure the backend URL, test connectivity, inspect available services and invoke at least one verified operation (or see a clear explanation if the backend currently exposes no safe invokable operation).
- No secrets are committed or written to logs.
- The console remains independently runnable and does not import backend internals.

**Status:** Ready to start after/alongside targeted Phase 0 reconnaissance. Phase 1 must not invent backend endpoints; unknown contracts should be isolated behind adapters and recorded as blockers.

### Phase 2 — schema-driven dynamic UI

**Goal:** reduce bespoke frontend code by rendering controls from stable capability metadata.

Work items:
- [ ] Agree capability descriptor fields and versioning.
- [ ] Confirm JSON Schema draft/version and supported subset.
- [ ] Implement schema inspection and validation.
- [ ] Implement reusable form rendering for supported primitive, enum, object and array types.
- [ ] Display unsupported constructs explicitly.
- [ ] Add contextual descriptions, required indicators and safe defaults.
- [ ] Add execution history with secret-safe persistence policy.

Exit criteria:
- A new capability following the contract can be rendered without a bespoke page, with backend validation remaining authoritative.

**Status:** Planned; dependent on Phase 0 contract findings.

### Phase 3 — protocol explorers

**Goal:** provide protocol-specific tooling where the backend actually exposes those interfaces.

Work items:
- [ ] Inspect the backend's inbound MCP transport and authentication.
- [ ] Implement MCP tool/resource/prompt discovery and permitted test invocation.
- [ ] Evaluate GraphQL only against concrete pyx-console data needs.
- [ ] If justified, run a read-only GraphQL pilot using the existing application/service layer.
- [ ] Add GraphQL Explorer only if the pilot passes the documented decision criteria.

Exit criteria:
- MCP inspection works against the verified server contract.
- GraphQL is either supported by pilot evidence or explicitly deferred/rejected with rationale.

**Status:** Planned; GraphQL remains optional.

### Phase 4 — intelligent interaction

**Goal:** add contextual guidance and optional AI-assisted workflows without bypassing backend controls.

Work items:
- [ ] Add relationships between capabilities, resources and executions where the backend exposes them.
- [ ] Add deterministic related-action suggestions.
- [ ] Define a constrained AI tool catalogue and structured plan format.
- [ ] Enforce user permissions, policy checks, confirmation gates, timeouts and audit trails.
- [ ] Add natural-language planning and execution reporting.
- [ ] Ensure AI can be disabled without affecting manual operation.

Exit criteria:
- AI plans invoke only approved capabilities under the same authorization model as manual actions.
- Consequential actions require explicit approval.
- Every invocation is traceable.

**Status:** Planned.

## 4. Cross-cutting engineering requirements

- Keep pyx-console independent of backend domain/application imports.
- Keep backend services authoritative for validation, authorization and execution.
- Use adapters so UI pages do not depend on transport details.
- Set connection/read timeouts and handle cancellation.
- Do not log access tokens, credentials or sensitive payload fields.
- Never commit real secrets; provide a sanitized `.env.example`.
- Treat client-side validation as usability support, not a security boundary.
- Add tests for normal responses and failure modes.
- Document all verified endpoints with their source location or API reference.
- Keep optional integrations (MCP, GraphQL, AI) out of the mandatory Phase 1 dependency set.

## 5. Technical decision register

Use statuses: **Proposed**, **Accepted**, **Validated**, **Deferred**, **Rejected**.

| ID | Decision | Status | Rationale / validation needed |
|---|---|---|---|
| D-001 | Keep pyx-console in a separate repository and deployment lifecycle | Accepted | Independent frontend companion; avoid coupling GUI to backend domain logic |
| D-002 | Use NiceGUI as the initial frontend framework | Proposed | Best fit for Python-first multi-page developer workbench; validate run/deployment/auth needs |
| D-003 | Start with REST/HTTP integration | Proposed | Conventional path for a separate frontend; verify actual backend routes first |
| D-004 | Use JSON Schema for future dynamic capability forms | Proposed | Language-neutral contract; select draft and supported subset during Phase 2 |
| D-005 | Keep GraphQL optional | Accepted | Add only if a read-only pilot demonstrates concrete value |
| D-006 | Treat MCP as an optional protocol explorer/client | Proposed | Align with backend inbound MCP role; inspect actual transport and tools |
| D-007 | Add AI assistance after deterministic discovery and execution | Accepted | Safer, testable progression; AI remains optional and policy-controlled |
| D-008 | Require confirmation for consequential actions | Accepted | Prevent unintended destructive, external or costly operations |
| D-009 | Prefer standard interface discovery (OpenAPI for REST, native MCP discovery for MCP); add a custom capability catalogue only for demonstrated semantic gaps | Proposed | Avoid a bespoke discovery protocol and duplicated metadata; validate against actual backend source |

## 6. Decision log

Append newest entries at the top. Each entry should include date, decision, evidence, consequences and affected documents.

| Date | Entry | Evidence / follow-up |
|---|---|---|
| 2026-12-16 | Discovery strategy proposed: inspect and consume OpenAPI for REST and native MCP discovery for MCP; only add a backend capability descriptor if those contracts lack required application-level metadata. | Needs Phase 0 validation against `pyx-be-skeleton` source and runtime. |
| 2026-12-16 | Initial roadmap established from the three design documents and project discussion. | All architectural and integration assumptions remain subject to Phase 0 source inspection. |

## 7. Change log

| Date | Change |
|---|---|
| 2026-12-16 | Initial living roadmap created. |
| 2026-12-16 | Added standards-first discovery strategy and Phase 0 verification tasks. |
