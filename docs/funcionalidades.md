# Funcionalidades

## Capacidades analíticas

O HDI Analytics organiza recursos de inteligência de dados para apoiar análises epidemiológicas e decisões de gestão em saúde.

As capacidades documentadas na arquitetura incluem:

- Análise de séries históricas de indicadores.
- Visualização de informações por território e período.
- Indicadores epidemiológicos e gerenciais.
- Dashboards para interpretação de dados.
- Organização de informações por escopo institucional ou territorial.
- Avaliação de qualidade e rastreabilidade dos dados.

A disponibilidade dessas capacidades varia conforme o módulo, a fonte de dados e o estágio de validação.

## Critérios de disponibilidade

Uma funcionalidade somente deve ser anunciada como ativa quando atender aos seguintes critérios:

1. Fonte identificada e período de referência visível.
2. Definição aprovada do indicador.
3. Escopo de acesso autorizado aplicado.
4. Tratamento definido para ausência de dados e falhas.
5. Teste automatizado ou validação operacional registrada.

## Estados das funcionalidades

| Estado | Significado |
| --- | --- |
| Disponível | Capacidade validada no ambiente e escopo informados. |
| Em validação | Implementação existente com verificações pendentes. |
| Histórico disponível | Análise limitada ao período e à base identificados. |
| Planejado | Capacidade prevista, sem confirmação de entrega. |

## Limitações importantes

- A presença de um indicador na arquitetura não comprova sua disponibilidade em produção.
- A atualização depende da periodicidade e da qualidade da fonte.
- Informações históricas não representam monitoramento em tempo real.
- Resultados analíticos devem ser interpretados conforme suas limitações metodológicas.

!!! info "Transparência"
    A documentação de cada módulo deve informar seu estado de referência, suas fontes e suas limitações conhecidas.
