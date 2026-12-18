# HDI Intelligence Engine

## Visão geral

O HDI Intelligence Engine é o motor de inteligência de dados
do ecossistema HDI, desenvolvido pela Info Service Technology.

Seu objetivo é apoiar gestores na identificação de tendências,
investigação de problemas, priorização de intervenções e
avaliação dos resultados em saúde.

A pergunta norteadora do motor é:

> Quais doenças apresentam tendência de crescimento?
> Em quais territórios? Em qual horizonte temporal?
> Com qual grau de incerteza?
> E como podemos nos preparar antes do agravamento da situação?

## Arquitetura de dados

A arquitetura organiza os dados em três camadas:

| Camada | Responsabilidade |
| --- | --- |
| Bronze / SOR | Preservação dos dados de origem |
| Prata / SOT | Padronização, tratamento e validação |
| Ouro / SPEC | Produtos de dados especializados para consumo analítico |

A organização utiliza princípios de Data Mesh, Data Products,
Data Contracts e Data Lineage, com controles de qualidade,
versionamento, rastreabilidade e reprodutibilidade.

![Arquitetura conceitual](assets/intelligence-engine/arquitetura.svg)

[Fonte Mermaid](assets/intelligence-engine/arquitetura.mmd)

## Modelagem preditiva

A tuberculose constitui o primeiro caso de estudo do motor
preditivo experimental.

O estudo contempla estimativas retrospectivas com horizontes
de um, dois e três meses, comparação com observações históricas
e intervalos de predição.

Os intervalos representam a incerteza das estimativas.
Não constituem garantia de ocorrência dos valores previstos.

![Processo de validacao](assets/intelligence-engine/validacao.svg)

[Fonte Mermaid](assets/intelligence-engine/validacao.mmd)

## Validação e evidências

Em dezembro de 2026, a reconciliação interna do produto
experimental V2 verificou:

- 4.212 registros de previsão reconciliados.
- 468 observações distintas.
- Zero divergências internas no recorte avaliado.

A validação integrada final, realizada em 18/12/2026,
registrou 2.211 testes Pytest aprovados, 113 testes unittest
e 14 testes de frontend aprovados.

Cinco testes dependentes de evidências locais Gold
permaneceram ignorados. A cobertura de código do
Intelligence Engine atingiu 99,75%, índice que não
representa a precisão das estimativas epidemiológicas.

Esses resultados demonstram consistência técnica no escopo
avaliado, mas não certificam a completude epidemiológica
nem a eficácia de previsões futuras.

## Comparação com fontes oficiais

A investigação experimental comparou as observações
do HDI com os totais do TabNet da Secretaria de Estado
de Saúde do Rio de Janeiro, por mês de notificação.

| Período | HDI observado | SES-RJ | Diferença |
| --- | ---: | ---: | ---: |
| Abril de 2026 | 1.304 | 1.457 | 153 |
| Maio de 2026 | 1.351 | 1.498 | 147 |
| Junho de 2026 | 1.269 | 1.408 | 139 |
| **Total** | **3.924** | **4.363** | **439** |

A referência estadual consultada em 17/12/2026 informava
base de 01/12/2026.

A diferença agregada corresponde a 10,06% do total estadual.
Sua causa permanece indeterminada.

A equivalência integral entre os critérios e versões das
fontes não foi certificada. Esta comparação não constitui
validação prospectiva do modelo.

![Reconciliacao de fontes](assets/intelligence-engine/reconciliacao.svg)

[Fonte Mermaid](assets/intelligence-engine/reconciliacao.mmd)

Fonte: [TabNet da SES-RJ](https://sistemas.saude.rj.gov.br/tabnetbd/dhx.exe?sinan/tf_tuberculose.def).

## Governança e situação atual

O produto V2 está em fase experimental.

A homologação técnica em ambiente de desenvolvimento
não representa autorização para publicação oficial
das previsões ou utilização operacional do modelo.

A integração experimental V2 foi concluída e homologada
em ambiente local de desenvolvimento, incluindo:

- API autenticada e controle territorial.
- Documentação OpenAPI/Swagger.
- Interface integrada ao HDI, preservando a V1.
- Avaliação retrospectiva de 2025 e de janeiro a junho
  de 2026, com dados preliminares.

A validação prospectiva, a publicação oficial das
previsões e a utilização operacional permanecem pendentes.

O motor foi concebido para apoiar a decisão humana,
e não substituir profissionais ou gestores de saúde.
