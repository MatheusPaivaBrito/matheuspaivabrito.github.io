# AtlasCore

## Problema de engenharia

AtlasCore, também chamado de Atlas, é uma fundação backend privada em Python para criar aplicações modulares, automações e produtos digitais. O ponto de partida reúne scaffolding, componentes compartilhados e convenções para interfaces, persistência e testes. O desafio é reaproveitar o trabalho de base e permitir que cada aplicação evolua com suas próprias regras.

## Capacidades e stack

- **Geração de projetos.** O scaffolding cria a estrutura inicial, com suporte de documentação e verificações automatizadas. Primitivas compartilhadas atendem necessidades transversais de HTTP, validação, persistência e observabilidade.
- **APIs e contratos.** FastAPI e Pydantic dão suporte a contratos HTTP tipados e à documentação OpenAPI. Esquemas versionados explicitam expectativas em integrações.
- **Dados e identidade.** PostgreSQL e SQLAlchemy sustentam a modelagem relacional. Alembic versiona mudanças de esquema. A base contempla identidade e autorização, além de Redis para estado temporário.
- **Mensageria.** A base demonstra processamento assíncrono com outbox e Kafka. Conceitualmente, a outbox permite registrar a intenção de publicar junto à mudança de estado e tratar a publicação como uma responsabilidade separada.

## Arquitetura e trade-offs

O projeto aplica **DDD** seletivamente para dar nomes aos conceitos e delimitar responsabilidades de domínio. **Vertical Slices** aproximam interface, validação e comportamento em torno de uma capacidade. Princípios de **Clean Architecture** orientam fronteiras em que dependências de persistência ou integração precisam ser substituíveis. A separação entre **comandos e consultas** aparece no nível da aplicação, onde escrever e ler podem exigir modelos distintos.

O reaproveitamento traz um custo de coordenação. Uma mudança em código compartilhado afeta seus consumidores, enquanto uma aplicação gerada pode evoluir de forma independente e incorporar melhorias da base em seu próprio ritmo. Na mensageria, separar a confirmação de uma mudança da entrega do evento facilita o tratamento assíncrono e exige acompanhar falhas e reentregas.

## Qualidade e operação

Pytest cobre componentes, contratos e integrações controladas. Ruff e verificações automatizadas em CI ajudam a identificar regressões. Docker Compose apoia ambientes locais reproduzíveis, e os artefatos de Kubernetes servem como configuração declarativa de referência. A documentação bilíngue em MkDocs, os registros de decisão e os recursos de diagnóstico complementam a base.

## Competências demonstradas

Projeto de fundações reutilizáveis, decomposição modular, evolução de contratos e esquemas, integração assíncrona e documentação arquitetural.
