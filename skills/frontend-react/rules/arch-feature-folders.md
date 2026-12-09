---
title: Código agrupado por feature, colocado com quem usa
impact: HIGH
tags: architecture, folders, colocation
---

## Pastas por feature

Agrupar por tipo técnico (`components/`, `hooks/`, `services/`, `types/` globais) espalha uma feature por quatro pastas, e tudo vira "compartilhado". Agrupe por feature e coloque cada arquivo perto de quem o usa. Algo só sobe para `shared/` quando uma segunda feature precisar.

**Errado:**

```
src/
  components/OrderRow.tsx
  hooks/useOrders.ts
  services/orderService.ts
  types/order.ts
```

**Certo:**

```
src/
  features/
    orders/
      api.ts          # requests + schemas zod
      queries.ts      # hooks de query/mutation + key factory
      components/
        OrderRow.tsx
        OrdersTable.tsx
      OrdersPage.tsx
  components/ui/      # design system (Button, Input, ...)
  lib/                # utilitários genéricos (cn, http client)
```

Uma feature não importa de dentro de outra feature. Se precisar, o código vai para `lib/` ou para o design system. Siga a estrutura existente do projeto quando ela já estiver definida.
