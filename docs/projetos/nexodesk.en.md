# NexoDesk

## Purpose

NexoDesk brings customer support into a shared workspace for business teams. It helps teams follow customer requests and see the current state of work in progress.

[Visit the NexoDesk website](https://nexomktdigital.com.br/)

## Engineering problem

NexoDesk is a B2B customer support system. The backend must keep concurrent changes consistent and keep the interface informed as state evolves. Each operation must also respect the requester's access context.

## Capabilities and stack

- **Typed APIs.** Python, FastAPI, and Pydantic support input validation, structured responses, and consistent error handling.
- **Persistence and access.** PostgreSQL, SQLAlchemy, and Alembic support relational modeling and schema evolution. The backend applies contextual authorization to operations.
- **Messaging and real-time updates.** The project uses messaging for asynchronous processing and WebSocket for interface updates. Adapters encapsulate external integrations and support testing with controlled dependencies.

## Architecture and trade-offs

Organizing the backend by domain keeps rules that change together close to one another. Conceptually, the transaction boundary determines which changes must commit together. Messaging accommodates asynchronous work, while WebSocket communicates changes to the interface. Each responsibility has its own consistency requirements.

In a **hypothetical example**, two people try to change the same record at the same time. The operation must be evaluated against the state in which it will commit. If a message is delivered again, idempotency prevents its effect from being repeated. For the interface, receiving an update quickly and displaying consistent state are separate goals.

## Quality and operations

Tests for rules, contextual authorization, and HTTP contracts verify complementary behaviors. Controlled dependencies help reproduce integration scenarios. Versioned migrations, static analysis, and CI checks support backend evolution. Containers, health checks, and metrics instrumentation support operational validation.

## Skills demonstrated

API design, transactional modeling under concurrency, contextual authorization, event-driven integration, and real-time communication.
