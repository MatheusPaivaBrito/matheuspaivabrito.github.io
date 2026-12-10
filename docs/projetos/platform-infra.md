# Platform Infra

## Problema de engenharia

Platform Infra reúne observabilidade para serviços conteinerizados. Durante um diagnóstico, métricas ajudam a localizar uma mudança de comportamento, logs dão contexto aos eventos e o rastreamento distribuído ajuda a acompanhar uma operação que atravessa serviços. A plataforma combina esses sinais com rotinas reproduzíveis de validação.

## Capacidades e stack

- **Telemetria.** OpenTelemetry e Grafana Alloy apoiam instrumentação e coleta. Prometheus, Loki e Tempo dão suporte a métricas, logs e rastros, respectivamente.
- **Acompanhamento.** Grafana oferece painéis para investigação. Alertas complementam os painéis ao chamar atenção para sinais que exigem triagem.
- **Ambiente e automação.** Linux e Docker Compose sustentam a organização dos serviços. Python e Make padronizam rotinas operacionais e verificações recorrentes.

## Arquitetura e trade-offs

A separação conceitual é entre **coleta**, que recebe e prepara sinais, **armazenamento**, que os organiza para consulta, e **visualização**, que os apresenta para investigação. Cada tipo de sinal responde a perguntas diferentes e tem um custo próprio de coleta e consulta.

Em um **exemplo hipotético**, um painel indica aumento de latência. Rastros ajudam a identificar em que etapa o tempo foi gasto, e logs dão contexto sobre o que ocorreu naquela etapa. Nas métricas, rótulos com muitos valores distintos aumentam o número de séries. O detalhamento precisa ser proporcional às perguntas que o painel ou alerta ajuda a responder.

## Qualidade e operação

Testes automatizados, verificações de funcionamento e integração contínua apoiam a validação de mudanças na infraestrutura. Guias de validação, diagnóstico e recuperação em MkDocs ajudam a reproduzir verificações e orientar a manutenção.

## Competências demonstradas

Integração de sinais de observabilidade, leitura de telemetria, automação operacional, validação de infraestrutura declarativa e documentação de diagnóstico.
