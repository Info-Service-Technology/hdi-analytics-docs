# Arquitetura do HDI Analytics

## Visão geral

O HDI Analytics utiliza uma arquitetura modular para organizar o processamento, a análise e a apresentação de informações em saúde.

A plataforma separa os serviços de aplicação, as camadas analíticas e as interfaces utilizadas pelos usuários.

## Componentes principais

### Interface web

A interface disponibiliza visualizações, indicadores e recursos de navegação conforme as funcionalidades e permissões disponíveis.

### Serviços de aplicação

Os serviços de backend disponibilizam APIs para autenticação, autorização, consultas analíticas e funcionalidades específicas dos módulos.

### Processamento de dados

Os processos analíticos contemplam ingestão, transformação, validação e organização de dados provenientes de fontes autorizadas.

### Camadas analíticas

A arquitetura considera a separação entre dados de origem, informações tratadas e indicadores destinados ao consumo gerencial.

## Organização por tenant

O modelo de acesso considera diferentes escopos institucionais e territoriais.

As consultas devem respeitar as permissões aplicáveis ao tenant, evitando acesso indevido a informações de outros escopos.

## Evolução modular

Os módulos compartilham componentes da plataforma, mas podem apresentar diferentes níveis de implementação e homologação.

## Limites desta documentação

Esta página apresenta uma visão arquitetural pública e conceitual.

Não são divulgados detalhes de infraestrutura interna, configurações de rede, credenciais, procedimentos administrativos ou mecanismos operacionais sensíveis.

A descrição arquitetural não representa garantia de que todos os componentes planejados estejam disponíveis em produção.
