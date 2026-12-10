# AtlasCore

## Engineering problem

AtlasCore, also known as Atlas, is a private Python backend foundation for building modular applications, automations, and digital products. It provides scaffolding, shared components, and conventions for interfaces, persistence, and testing. The challenge is to reuse the groundwork while allowing each application to evolve with its own rules.

## Capabilities and stack

- **Project generation.** Scaffolding creates an initial structure supported by documentation and automated checks. Shared primitives cover cross-cutting needs in HTTP, validation, persistence, and observability.
- **APIs and contracts.** FastAPI and Pydantic support typed HTTP contracts and OpenAPI documentation. Versioned schemas make integration expectations explicit.
- **Data and identity.** PostgreSQL and SQLAlchemy support relational modeling. Alembic versions schema changes. The foundation includes identity and authorization capabilities, with Redis for temporary state.
- **Messaging.** The foundation demonstrates asynchronous processing with an outbox and Kafka. Conceptually, an outbox records the intent to publish alongside a state change and treats publication as a separate responsibility.

## Architecture and trade-offs

The project uses **DDD** selectively to name domain concepts and define boundaries. **Vertical Slices** group interfaces, validation, and behavior around a capability. **Clean Architecture** principles guide boundaries where persistence or integration dependencies need to be replaceable. **Commands and queries** are separated at the application level where reads and writes may benefit from different models.

Reuse comes with coordination costs. Changes to shared code affect its consumers, while a generated application can evolve independently and adopt foundation improvements at its own pace. In messaging, separating confirmation of a change from event delivery supports asynchronous processing and makes tracking failures and redelivery necessary.

## Quality and operations

Pytest covers components, contracts, and controlled integrations. Ruff and automated CI checks help catch regressions. Docker Compose supports reproducible local environments, and the Kubernetes artifacts provide declarative reference configuration. Bilingual MkDocs documentation, decision records, and diagnostic capabilities support the foundation.

## Skills demonstrated

Reusable foundation design, modular decomposition, contract and schema evolution, asynchronous integration, and architecture documentation.
