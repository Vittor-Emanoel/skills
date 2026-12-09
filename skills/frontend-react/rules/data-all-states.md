---
title: UI trata loading, erro e vazio
impact: HIGH
tags: data-fetching, ux, error-handling
---

## UI trata loading, erro e vazio

Todo componente que mostra dado remoto tem quatro estados: carregando, erro, vazio e com dado. Código que só trata o caminho feliz renderiza tela em branco ou quebra com `undefined`.

**Errado:**

```tsx
const { data } = useOrders(filters)
return <ul>{data?.map((o) => <OrderRow key={o.id} order={o} />)}</ul>
```

**Certo:**

```tsx
const { data: orders, status, error, refetch } = useOrders(filters)

if (status === 'pending') return <OrdersSkeleton />
if (status === 'error') return <ErrorState error={error} onRetry={refetch} />
if (orders.length === 0) return <EmptyState title="Nenhum pedido encontrado" />

return <ul>{orders.map((o) => <OrderRow key={o.id} order={o} />)}</ul>
```

Use skeleton com o formato do conteúdo em vez de spinner solto quando o layout é previsível. Mutations mostram feedback de sucesso e de erro, e desabilitam o botão enquanto rodam.
