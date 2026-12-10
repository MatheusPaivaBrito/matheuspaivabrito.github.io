# Rúbrica

## Purpose

Rúbrica brings PDF document management and electronic signing into one platform. It gives teams one place to organize versions, request signatures, and consult the history associated with a document.

[Visit the Rúbrica website](https://rubricasignature.com/)

## Engineering problem

Rúbrica is a web platform for document management and electronic signing of PDFs. The challenge is to preserve the link between a file version, the outcome of an operation, and its history, including when concurrent changes or external dependencies are involved.

## Capabilities and stack

- **Document lifecycle.** Version management, PDF viewing, integrity checks, and traceable history.
- **Backend.** Python, FastAPI, and OpenAPI for the APIs, with PostgreSQL, SQLAlchemy, and Alembic for transactional persistence and schema evolution.
- **Frontend.** Angular and TypeScript for viewing documents and following operations, including loading, confirmation, and error states.
- **Access and integration.** Authorization accounts for the resource and operation context. Adapters define boundaries around interactions with external services.

## Architecture and trade-offs

Separating queryable metadata from binary content lets each use suitable storage. This separation requires preserving the link between the version being viewed, its file, and its associated records. In a **hypothetical example**, a new revision can be created while an operation on an earlier revision is in progress. Traceability depends on a stable identifier for the version used.

Transactions group related database changes. When an external service participates, the gap between local confirmation and the external result still needs to be handled. Repetition and partial failure are distinct scenarios to model and test.

## Quality and operations

Rule tests, integration with disposable dependencies, and browser journeys verify different aspects of the system. Scenarios with simulated providers or API responses provide evidence about application behavior under controlled conditions. Acceptance testing with real providers is a separate step. Docker, CI checks, aggregate instrumentation, and operational documentation support development and diagnosis.

## Skills demonstrated

Document lifecycle modeling, integrity and versioning, contextual authorization, cross-system consistency, typed interfaces, and layered testing.
