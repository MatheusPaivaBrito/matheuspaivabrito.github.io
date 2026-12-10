# NexoDesk

## Propósito

O NexoDesk reúne o atendimento ao cliente em um espaço de trabalho para equipes de empresas. A proposta é facilitar o acompanhamento das solicitações e dar à equipe uma visão atualizada do trabalho em andamento.

[Visitar o site do NexoDesk](https://nexomktdigital.com.br/)

## Problema de engenharia

NexoDesk é um sistema B2B de atendimento ao cliente. O backend precisa preservar a coerência de mudanças feitas em paralelo e manter a interface informada conforme o estado evolui. Cada operação também precisa respeitar o contexto de acesso de quem a solicita.

## Capacidades e stack

- **APIs tipadas.** Python, FastAPI e Pydantic sustentam a validação de entradas, respostas estruturadas e tratamento consistente de erros.
- **Persistência e acesso.** PostgreSQL, SQLAlchemy e Alembic apoiam modelagem relacional e evolução de esquema. O backend aplica autorização contextual às operações.
- **Mensageria e tempo real.** O projeto usa mensageria para processamento assíncrono e WebSocket para atualização da interface. Adaptadores encapsulam integrações externas e permitem exercitá-las com dependências controladas.

## Arquitetura e trade-offs

A organização por domínios ajuda a manter próximas as regras que mudam juntas. Em termos conceituais, a fronteira transacional define quais mudanças precisam ser confirmadas em conjunto. A mensageria acomoda trabalho assíncrono, enquanto o WebSocket comunica mudanças à interface. Cada responsabilidade tem critérios próprios de consistência.

Em um **exemplo hipotético**, duas pessoas tentam alterar o mesmo registro ao mesmo tempo. A operação precisa ser avaliada em relação ao estado em que será confirmada. Se uma mensagem for entregue novamente, a idempotência evita repetir seu efeito. Para a interface, receber uma atualização rapidamente e exibir um estado coerente são objetivos distintos.

## Qualidade e operação

Testes de regras, autorização contextual e contratos HTTP verificam comportamentos complementares. Dependências controladas ajudam a reproduzir cenários de integração. Migrações versionadas, análise estática e verificações de CI apoiam a evolução do backend. Contêineres, verificações de saúde e instrumentação de métricas apoiam a validação operacional.

## Competências demonstradas

Design de APIs, modelagem transacional sob concorrência, autorização contextual, integração orientada a eventos e comunicação em tempo real.
