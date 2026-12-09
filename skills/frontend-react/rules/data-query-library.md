---
title: Server state na lib de query, sem fetch em useEffect
impact: HIGH
tags: data-fetching, tanstack-query, useEffect
---

## Server state na lib de query

`fetch` + `useState` + `useEffect` reimplementa mal cache, deduplicação, cancelamento, retry, refetch e status, e cada tela acaba com uma versão diferente. Dado do servidor vive na lib de query (TanStack Query por padrão), dentro de um hook da feature.

**Errado:**

```tsx
function Orders() {
  const [orders, setOrders] = useState<Order[]>([])
  const [loading, setLoading] = useState(true)
  useEffect(() => {
    fetch('/api/orders').then((r) => r.json()).then((d) => {
      setOrders(d)
      setLoading(false)
    })
  }, [])
}
```

**Certo:**

```ts
export function useOrders(filters: OrderFilters) {
  return useQuery({
    queryKey: orderKeys.list(filters),
    queryFn: ({ signal }) => getOrders(filters, { signal }),
  })
}
```

```tsx
function Orders() {
  const { data: orders, status, error } = useOrders(filters)
}
```

Componentes não chamam `fetch`/axios direto. A função de request fica na camada de API/serviços e o hook na camada de hooks, conforme `arch-project-structure`. State do cliente (modal aberto, aba ativa) continua em `useState` ou na store.
