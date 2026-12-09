---
title: Dado do servidor com TanStack Query, não useEffect + useState
impact: CRITICAL
tags: data, react-query
---

## Dado do servidor

Cache, loading, erro, refetch e paginação de dados remotos ficam no TanStack Query. `useEffect` + `useState` + `fetch` reimplementa isso pior e esquece cancelamento, repetição e invalidação. A chave de query é uma factory por feature.

**Errado:**

```tsx
const [orders, setOrders] = useState<Order[]>([])
const [loading, setLoading] = useState(true)
useEffect(() => {
  api.get('/orders').then((r) => setOrders(r.data)).finally(() => setLoading(false))
}, [])
```

**Certo:**

```tsx
export const ordersKeys = {
  all: ['orders'] as const,
  detail: (id: string) => [...ordersKeys.all, id] as const,
}

export const useOrders = () =>
  useQuery({ queryKey: ordersKeys.all, queryFn: fetchOrders })

export const useCancelOrder = () => {
  const client = useQueryClient()
  return useMutation({
    mutationFn: cancelOrder,
    onSuccess: () => client.invalidateQueries({ queryKey: ordersKeys.all }),
  })
}
```

Estado de UI local (aba aberta, modal) continua em `useState`; estado global do cliente só se for compartilhado de verdade (`frontend-react`, regras `state-`).
