# Technical Stack

## Backend

Python and FastAPI for HTTP APIs, with Pydantic and OpenAPI for validation and contracts. Contextual authorization and error handling help make API behavior verifiable. [NexoDesk](projetos/nexodesk.md)

## Data and messaging

PostgreSQL, SQLAlchemy, and Alembic for relational modeling, transactions, and schema evolution. Redis for temporary state, Kafka and the outbox pattern for asynchronous processing. [AtlasCore](projetos/atlascore.md)

## Architecture

Domain boundaries, vertical slices, reusable components, and adapters. Command and query separation where reads and writes benefit from different models. [AtlasCore](projetos/atlascore.md)

## Frontend

Angular and TypeScript for typed interfaces, asynchronous UI states, and document viewing. Prerendering and technical SEO for content sites. [Rúbrica](projetos/rubrica.md) · [SIB](projetos/sib.md)

## Quality

Pytest, Vitest, and Playwright for testing rules, contracts, integrations, and browser journeys according to risk. Static analysis, CI, and technical documentation support software evolution. [Rúbrica](projetos/rubrica.md)

## Observability and infrastructure

Linux and Docker Compose for reproducible environments. OpenTelemetry, Alloy, Prometheus, Loki, Tempo, and Grafana for working with metrics, logs, and traces. Python and Make for validation and maintenance routines. [Platform Infra](projetos/platform-infra.md)
