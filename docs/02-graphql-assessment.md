# GraphQL assessment for pyx-be-skeleton

## 1. Executive recommendation

Treat GraphQL as an **optional API adapter**, not as a mandatory architectural foundation. Implement it only if real client use cases justify flexible, nested data queries across the backend's application model. Keep business rules and use cases in the existing application/service layer; GraphQL resolvers should delegate to those services.

The backend's previously selected architectural direction is:

- application model: multi;
- MCP role: inbound;
- custom application hosting: hybrid.

Those decisions favour multiple protocol adapters over a single mandatory interface. REST/HTTP, MCP and GraphQL serve different purposes and can coexist.

> Status: this is an architectural assessment, not a source-code audit. The current repository has not yet been inspected module by module to establish whether GraphQL is already present or which data relationships warrant it.

## 2. What GraphQL is

GraphQL is a typed API query language and execution model. A client requests the fields it needs from a schema; the server resolves those fields. It is not a database, ORM or frontend framework.

Core concepts:

- **Schema and types:** the public contract describing available objects and operations.
- **Queries:** read operations.
- **Mutations:** operations that change state.
- **Subscriptions:** event-oriented updates where supported.
- **Introspection:** schema discovery by compatible clients and tools.
- **Resolvers:** functions that obtain values, ideally by delegating to application services.

## 3. REST, MCP and GraphQL are not interchangeable

| Interface | Primary purpose | Typical consumer |
|---|---|---|
| REST/HTTP | Resource-oriented application integration and conventional commands | Web/mobile apps, automation, integrations |
| MCP | Expose tools, resources and prompts to AI clients | AI assistants and agent runtimes |
| GraphQL | Flexible querying of typed, related application data | Rich frontends and data clients |

MCP is about the interaction contract between AI clients and servers. GraphQL is about querying structured application data. A system can expose MCP tools that call application services, and independently expose GraphQL queries over the same application model.

## 4. When GraphQL would help this backend

GraphQL is worth considering when one or more of these conditions are demonstrated:

- Multiple clients need different projections of the same application data.
- UI screens need nested information spanning several related backend concepts.
- Clients are making many REST requests and stitching the results together.
- Strongly typed schema discovery materially improves frontend development.
- API evolution is creating pressure to add many specialized read endpoints.

For example, a console dashboard might need an application, its registered services, each service's status and the latest execution of selected tasks. GraphQL can express that as one client-defined selection. This is only an illustrative shape; the actual domain types must come from the repository's model.

## 5. Costs and risks

GraphQL adds operational and implementation responsibilities:

- schema and resolver lifecycle;
- authorization at object/field/operation boundaries;
- query depth, complexity and execution-time limits;
- N+1 query prevention and batching;
- caching strategy and observability;
- mutation idempotency and error semantics;
- subscription transport and resource management, if subscriptions are used.

GraphQL does not automatically make requests faster, simpler or more intelligent. Poorly constrained queries can be more expensive than a small number of well-designed REST endpoints.

## 6. Recommended placement in the architecture

```text
                 Application / service layer
            (use cases, validation, business rules)
                         /    |    \
                        /     |     \
                    REST     MCP   GraphQL
                    adapter adapter adapter
                        \     |     /
                    Infrastructure ports
             (persistence, messaging, external systems)
```

The application/service layer remains canonical. Resolvers should call application services rather than reach into persistence or duplicate business logic. MCP tools should likewise invoke approved application capabilities rather than call GraphQL merely to reuse it.

## 7. Python implementation option

**Strawberry GraphQL** is a reasonable Python candidate to evaluate, especially if the backend uses ASGI/FastAPI. The final choice should follow the repository's existing framework, dependency policy and test conventions. Do not add a GraphQL framework until the use cases and integration point are confirmed.

A minimal evaluation should cover:

- schema definition and typing;
- integration with the existing ASGI application;
- dependency injection of application services;
- authentication and field-level authorization;
- query complexity/depth limits;
- test client and observability support.

## 8. Proposed adoption strategy

### Step 1 — establish need

Identify concrete pyx-console views that require nested or client-selected data. Count REST calls and document the data relationships involved.

### Step 2 — define a read-only pilot

Choose a small, stable read model. Implement a GraphQL schema and resolvers that delegate to existing application services. Keep existing REST and MCP interfaces unchanged.

### Step 3 — evaluate operational controls

Add authentication, authorization, query limits, batching, logging and tests. Compare developer experience and performance against the existing REST approach.

### Step 4 — add mutations only when justified

Mutations should delegate to established use cases and preserve the same authorization, validation, idempotency and audit semantics as other entry points.

### Step 5 — decide whether to retain it

Keep GraphQL only if the pilot demonstrates material value for clients. Otherwise, avoid carrying the extra adapter and operational surface.

## 9. GraphQL and MCP integration

A bridge that maps GraphQL operations into MCP tools may be useful for experimentation, but it should not be assumed to be the core design. Automatically exposing every query or mutation as an AI tool can produce an excessively broad tool surface and increase risk. Prefer a curated set of purpose-built MCP capabilities with explicit descriptions, permissions and risk policies.

## 10. Decision criteria

Adopt GraphQL if the pilot demonstrates several of the following:

- fewer client round trips for important screens;
- meaningful reduction in frontend data-composition code;
- stable and useful schema discoverability;
- acceptable resolver complexity and performance;
- manageable authorization and operational controls.

Do not adopt it merely because the backend is multi-application or because an intelligent UI is planned. Neither requirement inherently needs GraphQL.

## 11. References

- GraphQL official documentation: https://graphql.org/learn/
- Strawberry GraphQL: https://strawberry.rocks/
- MCP specification and documentation: https://modelcontextprotocol.io/
