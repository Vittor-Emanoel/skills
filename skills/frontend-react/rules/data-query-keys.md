---
title: Query keys de uma factory por feature
impact: HIGH
tags: data-fetching, tanstack-query, query-keys
---

## Query keys de uma factory

Keys escritas à mão em cada lugar (`['orders']`, `['order', id]`, `['orders', 'list']`) divergem, e aí a invalidação não pega o que deveria. Uma factory por feature centraliza a hierarquia, e invalidar um prefixo invalida tudo abaixo dele.

**Errado:**

```ts
useQuery({ queryKey: ['orders', filters], ... })
useQuery({ queryKey: ['order', id], ... })
queryClient.invalidateQueries({ queryKey: ['orders-list'] }) // não bate com nenhuma
```

**Certo:**

```ts
// features/orders/queries.ts
export const orderKeys = {
  all: ['orders'] as const,
  lists: () => [...orderKeys.all, 'list'] as const,
  list: (filters: OrderFilters) => [...orderKeys.lists(), filters] as const,
  detail: (id: string) => [...orderKeys.all, 'detail', id] as const,
}

queryClient.invalidateQueries({ queryKey: orderKeys.lists() })
```

Toda variável que a `queryFn` usa entra na key.
