# Time Saving Restaurants

**Estágio da demonstração** · versão web em homologação. Os aplicativos iOS e Android estão em testes internos.
**Tipo:** Ecossistema web e mobile para restaurantes.

## Escopo

Plataforma de pedidos que reúne cardápio digital, montagem de pizza, acompanhamento e gestão da operação. O canal de compra adota a marca e as regras de preço de cada loja. A demonstração pública usa um pedido fictício na tela de acompanhamento e o pagamento online está desativado.

- Sites e experiência de compra para o cliente.
- Painel de gestão para a operação do restaurante.
- Aplicativo mobile e serviços compartilhados entre as superfícies.

## Stack

TypeScript, React, Next.js, React Native/Expo, Supabase/PostgreSQL e Cloudflare.

## Visão de arquitetura

Diagrama de alto nível das principais camadas e integrações.

```mermaid
flowchart LR
  Sites["Sites / compra"] --> Services["Serviços e contratos de domínio"]
  Admin["Painel de operação"] --> Services
  Mobile["App React Native / Expo"] --> Services
  Services --> Backend["Supabase: Auth, APIs e PostgreSQL"]
  Backend --> Integrations["Integrações operacionais"]
```

## Pontos de engenharia

- Separação entre loja, gestão e aplicativo.
- Modelagem para diferentes estabelecimentos e perfis de acesso.
- Compartilhamento de contratos e serviços entre web e mobile.

## Conheça

[Case no portfólio](https://luisbraghin.com.br/projetos/time-saving-restaurants/) · [Telas da demonstração](https://www.timesavingtech.com.br/restaurants#como-funciona) · [Plataforma com acesso restrito](https://restaurants.timesavingtech.com.br)

O código da aplicação permanece em repositórios privados. Este estudo apresenta o escopo técnico e os pontos de arquitetura do produto.
