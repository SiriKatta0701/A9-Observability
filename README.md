# Application Observability Lab

A Node.js and Express service instrumented with OpenTelemetry to practice distributed tracing across HTTP requests, Express routes, and MongoDB operations.

**Context:** University of Florida — Enterprise Software Engineering Practices coursework. This is a local learning project, not a deployed production service.

## What it demonstrates

- Express REST endpoints backed by a MongoDB collection.
- OpenTelemetry Node SDK with HTTP, Express, and MongoDB instrumentation.
- OTLP gRPC trace export to a local collector (port 4317) and periodic console metrics.
- Service identification as `todo-service`.

## Architecture

```text
HTTP client
    |
Express /todo endpoints --> MongoDB (local)
    |
OpenTelemetry SDK --> OTLP collector / tracing backend
    |
Console metric exporter
```

## Run locally

**Prerequisites:** Node.js and npm, a local MongoDB instance on port 27017, and an OTLP gRPC-compatible tracing backend or collector listening on port 4317 (for trace export).

```bash
npm ci
node --require ./tracing.js index.js
```

The tracing setup is preloaded so instrumentation starts before the application imports its dependencies.

```bash
curl http://localhost:3000/todo
curl http://localhost:3000/todo/1
```

| Endpoint | Purpose |
| --- | --- |
| `GET /todo` | Retrieve all sample tasks. |
| `GET /todo/:id` | Retrieve a task by its ID. |

The app inserts sample records on startup; repeated starts can add duplicates. Use a disposable local database. No automated test suite is configured in this repository.

## Repository guide

- [index.js](index.js) — Express routes and MongoDB integration
- [tracing.js](tracing.js) — OpenTelemetry instrumentation and exporters
- [package.json](package.json) — project dependencies
