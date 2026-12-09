---
title: Siga a estrutura de pastas do projeto; em projeto novo, separe lógica e view
impact: HIGH
tags: architecture, folders, structure
---

## Estrutura do projeto

Antes de criar arquivos, leia a árvore de `src/` e encaixe o código novo no padrão que já existe: mesmas pastas, mesmo estilo de nome de arquivo (PascalCase ou kebab-case) e mesma divisão de responsabilidades. Não introduza uma organização diferente (por feature, por exemplo) num projeto organizado por camada.

Padrões de referência:

Separação por camada, app/view (Fincheck):

```
src/
  app/
    config/
    contexts/
    entities/
    hooks/                useAuth.ts, useTransactions.ts
    services/
      authService/        index.ts, signin.ts, signup.ts
    utils/
  view/
    components/           Button.tsx, Input.tsx
    layouts/
    pages/
      Login/              index.tsx, useLoginController.ts
      Dashboard/
        components/
          Accounts/       index.tsx, useAccountsController.ts, AccountCard.tsx
        modals/
  Router/
```

Por rota, com API em arquivos por endpoint (pizzashop-web):

```
src/
  api/                    get-orders.ts, cancel-order.ts, mocks/
  components/ui/
  lib/                    axios.ts, react-query.ts, utils.ts
  pages/
    _layouts/
    app/orders/           orders.tsx, order-table-row.tsx, order-details.tsx
    auth/
```

Em projeto novo sem padrão definido, use a separação app/view com controller hooks (`arch-controller-hook`). Componentes usados por uma única página ficam dentro da pasta dela, e sobem para `view/components` quando uma segunda página precisar.
