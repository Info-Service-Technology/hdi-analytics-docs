# Dados, fontes e qualidade

## Governança dos dados

O HDI Analytics considera a governança e a rastreabilidade como elementos essenciais para a produção de indicadores de saúde.

A interpretação dos resultados deve considerar a origem dos dados, o período de referência, a metodologia e as limitações conhecidas.

## Fontes consideradas na arquitetura

| Fonte | Finalidade geral |
| --- | --- |
| DATASUS | Sistemas e bases de informação em saúde. |
| SINAN | Informações de agravos de notificação. |
| IBGE | Informações demográficas e territoriais. |
| Sistemas de atenção à saúde | Informações assistenciais, conforme integração autorizada. |
| Bases institucionais | Dados fornecidos por instituições mediante autorização e governança. |

A presença de uma fonte nesta tabela não significa que esteja conectada a todos os módulos ou disponível em produção.

## Qualidade dos dados

A arquitetura analítica considera as seguintes dimensões:

- **Completude:** presença dos dados necessários para a análise.
- **Unicidade:** identificação de duplicidades indevidas.
- **Validade:** conformidade com regras e formatos definidos.
- **Consistência:** coerência entre valores, períodos e classificações.
- **Integridade:** preservação das relações e estruturas necessárias.
- **Rastreabilidade:** identificação da origem e das transformações dos dados.

## Atualização e temporalidade

A periodicidade de atualização depende da fonte e dos processos de ingestão e validação.

Uma série histórica não deve ser apresentada como monitoramento em tempo real.

Sempre que aplicável, os indicadores devem informar o período efetivamente coberto.

## Critérios de publicação de indicadores

Antes de divulgar um indicador como validado, devem ser verificados:

1. Fonte identificada e período disponível.
2. Definição metodológica aprovada.
3. Escopo institucional ou territorial autorizado.
4. Tratamento de dados ausentes e falhas.
5. Evidência de teste ou validação operacional.

## Limitações analíticas

Diferenças de cobertura, atualização, classificação e qualidade entre fontes podem afetar a comparabilidade dos resultados.

Indicadores em validação devem ser identificados como provisórios, sem apresentação como resultados definitivos.
