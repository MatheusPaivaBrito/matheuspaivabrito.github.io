# Rúbrica

## Propósito

A Rúbrica reúne gestão documental e assinatura eletrônica de PDFs. A proposta é permitir que as equipes organizem versões, solicitem assinaturas e consultem o histórico associado ao documento em um único lugar.

[Visitar o site da Rúbrica](https://rubricasignature.com/)

## Problema de engenharia

Rúbrica é uma plataforma web de gestão documental e assinatura eletrônica de PDFs. O desafio é preservar a relação entre a versão de um arquivo, o resultado de uma operação e seu histórico, mesmo quando há mudanças concorrentes ou dependências externas envolvidas.

## Capacidades e stack

- **Ciclo documental.** Gestão de versões, visualização de PDFs, verificação de integridade e histórico rastreável.
- **Backend.** Python, FastAPI e OpenAPI para as APIs, com PostgreSQL, SQLAlchemy e Alembic para persistência transacional e evolução do esquema.
- **Frontend.** Angular e TypeScript para visualização de documentos e acompanhamento de operações, incluindo estados de carregamento, confirmação e erro.
- **Acesso e integração.** A autorização considera o contexto do recurso e da operação. Adaptadores delimitam a interação com serviços externos.

## Arquitetura e trade-offs

Separar metadados consultáveis do conteúdo binário permite tratá-los conforme suas necessidades de armazenamento. Essa separação exige preservar o vínculo entre a versão consultada, o arquivo correspondente e os registros associados. Em um **exemplo hipotético**, uma nova revisão pode ser criada durante uma operação iniciada sobre uma revisão anterior. A rastreabilidade depende da identificação estável da versão usada.

Transações agrupam alterações relacionadas no banco. Quando um serviço externo participa, ainda é preciso tratar o intervalo entre a confirmação local e o resultado externo. Repetição e falha parcial são cenários distintos para modelagem e testes.

## Qualidade e operação

Testes de regras, integração com dependências descartáveis e jornadas de navegador verificam aspectos diferentes do sistema. Cenários com provedores ou respostas de API simulados dão evidência sobre o comportamento da aplicação sob condições controladas. A homologação com provedores reais é uma etapa distinta. Docker, verificações de CI, instrumentação agregada e documentação operacional apoiam o desenvolvimento e o diagnóstico.

## Competências demonstradas

Modelagem de ciclos documentais, integridade e versionamento, autorização contextual, consistência entre sistemas, interfaces tipadas e testes em camadas.
