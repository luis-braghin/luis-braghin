# Abastece Pro

**Estado do painel** · Em produção.
**Tipo:** Plataforma operacional integrada a ERP.

## Escopo

Plataforma para lojas de conveniência, com leitura de dados do ERP, indicadores operacionais, jornada de compras e recursos de IA.

- Dashboards e apoio à decisão sobre a operação.
- Integração com o ERP e tratamento dos dados na camada de serviços.
- Assistente de IA para consultar indicadores e preparar sugestões para revisão pela equipe.

## Stack

React, TypeScript, Hono/Node.js, Supabase/PostgreSQL, SQL Server, Claude e Cloudflare.

## Visão de arquitetura

Diagrama de alto nível das principais camadas e integrações.

```mermaid
flowchart LR
  ERP["ERP / SQL Server"] --> Collector["Coleta de dados: somente leitura"]
  Collector --> API["API Hono / Node.js"]
  Web["Frontend React / TypeScript"] --> API
  API --> Data["Supabase / PostgreSQL"]
  API --> AI["API de IA"]
```

## Pontos de engenharia

- Leitura do ERP separada da interface web.
- Camada de API entre a aplicação, os dados operacionais e as integrações.
- Integração de modelos de IA com informações e regras do domínio.

## Conheça

[Aplicação](https://abastece-pro-br.com.br) · [Case no portfólio](https://luisbraghin.com.br/projetos/abastece-pro/) · [Demonstração com dados fictícios](https://demo.abastece-pro-br.com.br/completa)

O código da aplicação permanece em repositórios privados. Este estudo apresenta o escopo técnico e os pontos de arquitetura do produto.
