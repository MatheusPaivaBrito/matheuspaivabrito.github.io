# Stack Técnica

## Backend

Python e FastAPI para APIs HTTP, com Pydantic e OpenAPI para validação e contratos. Autorização contextual e tratamento de erros ajudam a tornar o comportamento da API verificável. [NexoDesk](projetos/nexodesk.md)

## Dados e mensageria

PostgreSQL, SQLAlchemy e Alembic para modelagem relacional, transações e evolução de esquemas. Redis para estado temporário, Kafka e outbox como recursos de processamento assíncrono. [AtlasCore](projetos/atlascore.md)

## Arquitetura

Fronteiras de domínio, fatias verticais, componentes reutilizáveis e adaptadores. Separação de comandos e consultas quando leitura e escrita pedem modelos diferentes. [AtlasCore](projetos/atlascore.md)

## Frontend

Angular e TypeScript para interfaces tipadas, tratamento de estados assíncronos e visualização de documentos. Prerenderização e SEO técnico em sites de conteúdo. [Rúbrica](projetos/rubrica.md) · [SIB](projetos/sib.md)

## Qualidade

Pytest, Vitest e Playwright para verificar regras, contratos, integrações e jornadas de navegador conforme o risco. Análise estática, CI e documentação técnica apoiam a evolução. [Rúbrica](projetos/rubrica.md)

## Observabilidade e infraestrutura

Linux e Docker Compose para ambientes reproduzíveis. OpenTelemetry, Alloy, Prometheus, Loki, Tempo e Grafana para trabalhar com métricas, logs e rastros. Python e Make para rotinas de validação e manutenção. [Platform Infra](projetos/platform-infra.md)
