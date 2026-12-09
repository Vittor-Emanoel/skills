---
title: Lógica com estado sai do JSX para hooks nomeados
impact: HIGH
tags: components, hooks, separation-of-concerns
---

## Lógica em hooks nomeados

Quando um componente acumula vários `useState`, queries, handlers e cálculos antes do `return`, extraia a lógica para um hook com nome de intenção (`useOrderFilters`, `useCheckout`). O componente fica responsável só pelo markup, e o hook pode ser testado sozinho.

**Errado:**

```tsx
export function OrdersPage() {
  const [search, setSearch] = useState('')
  const [status, setStatus] = useState<Status | 'all'>('all')
  const [page, setPage] = useState(1)
  const debounced = useDebounce(search, 300)
  const filters = { search: debounced, status, page }
  const { data, status: qs } = useOrders(filters)
  function handleStatus(s: Status | 'all') { setStatus(s); setPage(1) }
  // ... 120 linhas de JSX
}
```

**Certo:**

```tsx
export function OrdersPage() {
  const filters = useOrderFilters()
  const orders = useOrders(filters.value)
  return (
    <>
      <OrderFiltersBar {...filters} />
      <OrdersTable query={orders} />
    </>
  )
}
```

Hook encapsula comportamento, não só agrupa linhas: um hook `useOrdersPage` que devolve 15 valores só mudou a bagunça de lugar. Filtros de lista que devem sobreviver a reload e link compartilhado ficam na URL (search params), não em `useState`.
