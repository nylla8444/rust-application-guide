# Stage 6: Web Services

## Goal

Build HTTP APIs and services with clear routing, typed state, error responses, middleware, observability, and tests.

## Prerequisites

- Async basics.
- JSON and Serde.
- Error handling.
- Basic HTTP: methods, status codes, headers, request bodies, and responses.

## What you need to know

### Framework choice

Use [axum](https://docs.rs/axum/latest/axum/) when you want a modern Tokio-based web framework with typed extractors, explicit state, and Tower middleware.

Other ecosystems exist, but learning one framework deeply is better than sampling many shallowly.

### Web service shape

A maintainable service separates:

- routes;
- request and response DTOs;
- domain logic;
- persistence;
- authentication and authorization;
- error mapping;
- observability;
- configuration.

Keep handlers thin. A handler should extract request data, call application logic, and map the result into a response.

### Error responses

Do not leak internal error details to clients. Map internal errors to stable API errors:

- validation error: `400 Bad Request`;
- unauthenticated: `401 Unauthorized`;
- unauthorized: `403 Forbidden`;
- missing resource: `404 Not Found`;
- conflict: `409 Conflict`;
- unexpected failure: `500 Internal Server Error`.

### Middleware

Learn Tower concepts gradually:

- request/response layers;
- timeouts;
- request IDs;
- tracing;
- CORS;
- compression;
- body size limits.

### Testing

Test handlers and routers without binding a real port when possible. Keep business logic testable without HTTP.

## Design decisions

- What is the API versioning strategy?
- Are request and domain types separate?
- How is state shared across handlers?
- Where are authorization checks enforced?
- What is logged for each request?
- Can the service shut down gracefully?

## Common traps

- Putting all logic inside route handlers.
- Returning raw database errors to clients.
- Using global mutable state for convenience.
- Ignoring request body limits.
- Writing only manual browser or curl tests.

## Build something useful: Budget API

Create an HTTP service named `budget-api` for storing transactions and reading budget summaries. This turns your finance tracker into a small service you can query from scripts, dashboards, or a future desktop app.

### What it should do

- `POST /transactions` creates a transaction.
- `GET /transactions` lists transactions with optional month/category filtering.
- `GET /transactions/:id` returns one transaction.
- `GET /summary/monthly?month=2026-05` returns income, expenses, and balance.
- `GET /summary/categories?month=2026-05` returns spending by category.
- `GET /health` reports service health.

Start with in-memory storage. Move to a database in the database stage.

### Beginner-friendly V1

Implement transactions only: create, list, get by ID, monthly summary, and health.

### Useful V2

Add category filtering, budgets, update/delete, and account summaries.

### Shape of the app

```text
src/
  main.rs
  routes.rs       # router composition
  handlers.rs     # thin HTTP handlers
  model.rs        # domain types
  service.rs      # application logic
  error.rs        # API error mapping
  state.rs        # shared app state
```

Handlers should extract request data and call `service`. They should not contain the business rules.

### How to approach it

Define request and response types separately from domain types. For example, `CreateTransactionRequest` is not the same thing as `Transaction`. This makes validation explicit and prevents clients from setting server-owned fields.

Use `Arc` for shared state. If you start with a `Mutex<HashMap<...>>`, keep it behind a storage abstraction so the database version does not rewrite every handler.

### Rust you practice

- Axum extractors.
- Shared state.
- JSON request and response types.
- HTTP error mapping.
- Router tests without binding a public port.

### Done criteria

- Invalid URLs return `400`.
- Missing transactions return `404`.
- Unexpected failures return stable JSON errors.
- Business logic has tests outside HTTP.
- Requests are logged with `tracing`.

## More Apps To Build

- A URL shortener API with SQLite.
- A pastebin API with expiration.
- A job queue HTTP API with worker tasks.
- A small auth-protected budget API.

## References

- [axum documentation](https://docs.rs/axum/latest/axum/)
- [tower documentation](https://docs.rs/tower/latest/tower/)
- [tower-http documentation](https://docs.rs/tower-http/latest/tower_http/)
- [hyper documentation](https://docs.rs/hyper/latest/hyper/)
- [HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [Serde documentation](https://serde.rs/)
- [Tokio graceful shutdown topic](https://tokio.rs/tokio/topics/shutdown)
