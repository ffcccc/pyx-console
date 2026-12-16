# pyx-console — Python frontend and developer workbench

## 1. Purpose and scope

**pyx-console** is the name for the separate Python-based frontend application discussed alongside `pyx-be-skeleton` (this name replaces the earlier working label `pyx-be-console`). It is intended to be a developer workbench, backend administration interface, service testing environment and demonstration platform for dynamic and AI-assisted UI concepts.

The console should consume backend interfaces; it should not own backend domain logic or become a required runtime dependency of `pyx-be-skeleton`.

> Status: proposed companion application. The backend's current source and runtime API have not yet been audited in this document, so integration paths and feature names must be verified before implementation.

## 2. Framework recommendation

Start with **NiceGUI** as the preferred Python-first web UI framework.

Why:

- Python-centric development and a component-oriented UI model;
- forms, tables, dialogs, notifications, charts and multi-page applications;
- suitable for interactive admin and developer tooling;
- built on FastAPI/ASGI technology, which can be useful where the backend already uses a compatible stack.

Alternatives:

| Framework | Strong fit | Trade-off for this console |
|---|---|---|
| NiceGUI | Interactive admin console, service explorer, execution workbench | Best overall fit for a multi-page operational GUI |
| Streamlit | Rapid dashboards, data exploration and monitoring prototypes | Less natural for a complex application-style control plane |
| Gradio | AI demos, model interfaces and conversational prototypes | Less suited to a broad backend administration workbench |

The choice should be validated against deployment, authentication, session handling and compatibility requirements in the actual backend environment.

## 3. Product principles

- Separate repository and deployment lifecycle from the backend.
- API-first integration; use documented backend interfaces.
- No duplicated business logic.
- Schema-driven forms and result rendering wherever possible.
- Keep REST as the initial integration path unless the repository provides a better-supported interface.
- Add MCP and GraphQL clients as optional modules, not hard dependencies.
- Provide clear error handling, execution trace IDs and request/response inspection.
- Secure by default: authenticated connections, secret-safe logging, permission-aware controls and explicit confirmation for risky actions.

## 4. Proposed information architecture

### Overview

Backend connection status, health, registered applications, service counts and recent execution activity.

### Applications

Browse application instances, configuration and hosting information that the backend makes available to the caller.

### Services & capabilities

Discover services, inspect descriptions, operation metadata, input/output schemas and permissions.

### Execution Lab

Select an operation, render its inputs, submit a request, inspect the response and follow execution status. This is the most important first-release feature.

### MCP Explorer

Inspect the MCP tools, resources and prompts exposed by the backend and test permitted invocations.

### GraphQL Explorer

Optional page for schema exploration and query/mutation execution, enabled only if the backend's GraphQL adapter is implemented.

### Intelligent UI Lab

Experiment with schema-generated forms, contextual recommendations and eventually natural-language plan generation with approval and controlled execution.

## 5. Proposed technical architecture

```text
pyx-console (NiceGUI)
  |
  +-- pages/                 UI routes and page composition
  +-- components/            reusable forms, tables and viewers
  +-- services/              UI-facing discovery and execution logic
  +-- adapters/              REST, MCP and optional GraphQL clients
  +-- models/                frontend DTOs and capability metadata
  +-- config/                backend profiles and runtime settings
  |
  +---- HTTP / supported protocol interfaces ----> pyx-be-skeleton
```

The console should have a small client abstraction so pages do not construct HTTP or protocol requests directly. Adapters translate the console's needs into the backend's actual contracts. Frontend DTOs should not be mistaken for canonical domain models.

## 6. Suggested repository layout

```text
pyx-console/
├── pyproject.toml
├── README.md
├── docs/
│   ├── 01-intelligent-ui.md
│   ├── 02-graphql-assessment.md
│   └── 03-pyx-console-python-frontend.md
├── src/
│   └── pyx_console/
│       ├── main.py
│       ├── pages/
│       │   ├── overview.py
│       │   ├── applications.py
│       │   ├── capabilities.py
│       │   ├── execution_lab.py
│       │   ├── mcp_explorer.py
│       │   ├── graphql_explorer.py
│       │   └── intelligent_ui_lab.py
│       ├── components/
│       │   ├── dynamic_form.py
│       │   ├── schema_viewer.py
│       │   ├── result_viewer.py
│       │   └── execution_monitor.py
│       ├── adapters/
│       │   ├── base.py
│       │   ├── rest_client.py
│       │   ├── mcp_client.py
│       │   └── graphql_client.py
│       ├── services/
│       │   ├── discovery.py
│       │   └── execution.py
│       └── config/
│           └── settings.py
└── tests/
    ├── test_discovery.py
    ├── test_dynamic_form.py
    └── test_adapters.py
```

This is a proposed starting structure, not a requirement to create every module in the first commit. Keep the initial implementation deliberately small.

## 7. First-release scope (MVP)

1. Configure one or more backend connection profiles.
2. Test connectivity and display a clear health/connection state.
3. Discover the available services/capabilities using an existing backend interface, or a small agreed discovery endpoint if none exists.
4. Display operation descriptions and input schemas.
5. Generate forms for the supported JSON Schema subset.
6. Submit operations through the backend's supported API.
7. Display structured results, validation errors and execution status.
8. Record a local UI history of requests and correlation IDs without persisting secrets.

Do not start with AI orchestration, a full GraphQL IDE or comprehensive infrastructure administration. Those features depend on a stable integration contract and can follow later.

## 8. Phased roadmap

### Phase 0 — repository and API reconnaissance

Inspect `pyx-be-skeleton`; document its actual application entry points, protocols, authentication, service registry, configuration and execution model. Confirm how a separate console should connect in development and deployment.

### Phase 1 — connection and execution workbench

Create the NiceGUI application, backend client, connection profile, service list, generic invocation form and response viewer. Add automated tests with mocked backend responses.

### Phase 2 — schema-driven dynamic UI

Standardize capability metadata and JSON Schema support. Add reusable renderers, schema inspection, contextual help and execution history.

### Phase 3 — protocol explorers

Add MCP inspection and testing based on the backend's inbound MCP implementation. Add GraphQL Explorer only if a GraphQL adapter is approved and available.

### Phase 4 — intelligent interaction

Add contextual recommendations and then AI-assisted planning. Require policy checks and approval before risky operations. All invocations must use the same authenticated, authorized backend interfaces as manual actions.

## 9. Quality, security and testing

- Unit-test schema-to-form rendering and client adapters.
- Integration-test against a test backend or controlled fixtures.
- Test unavailable backend, timeout, malformed response and authorization failure states.
- Avoid logging credentials, tokens, sensitive request fields or full payloads by default.
- Store secrets outside source control and mask them in the UI.
- Apply server-side authorization; hiding a button is not access control.
- Use CSRF/session protections and secure deployment settings appropriate to the chosen authentication model.
- Set request timeouts, payload limits and sensible concurrency limits.
- Make long-running operations asynchronous in the UI where supported.

## 10. Definition of done for the MVP

- A developer can configure and test a backend connection.
- The console can list the capabilities the connected user is authorized to see.
- A supported capability schema produces a usable input form.
- A user can invoke the capability and inspect structured output or errors.
- Requests can be correlated with backend execution traces.
- Tests cover discovery, schema rendering and adapter behavior.
- The console can be run and deployed independently of the backend.

## 11. Decisions still required after source inspection

- Which backend API should be the initial integration contract?
- Does the current backend already expose capability discovery and JSON Schema metadata?
- What authentication and authorization mechanisms are implemented?
- Is there an existing execution/job model and event stream?
- Should development use a shared ASGI process or two separate processes? Separate deployment remains the default recommendation; same-process mounting should be considered only if it preserves isolation and lifecycle boundaries.
- What Python version and dependency constraints must the console follow?

## 12. References

- NiceGUI documentation: https://nicegui.io/documentation
- NiceGUI repository: https://github.com/zauberzeug/nicegui
- Streamlit documentation: https://docs.streamlit.io/
- Gradio documentation: https://www.gradio.app/docs
- FastAPI documentation: https://fastapi.tiangolo.com/
