---
title: Requisições independentes em paralelo
impact: HIGH
tags: data-fetching, waterfall, promise-all
---

## Requisições independentes em paralelo

Cada `await` em sequência soma a latência inteira de uma requisição. Se B não depende do resultado de A, dispare as duas juntas. Em componentes, o waterfall aparece quando um filho só começa a buscar depois que o pai terminou de carregar.

**Errado:**

```ts
const user = await getUser(id)
const orders = await getOrders(id)      // não depende de user
const settings = await getSettings(id)  // não depende de nada
```

```tsx
function Page({ id }: Props) {
  const { data: user } = useUser(id)
  if (!user) return <Spinner />
  return <Orders userId={id} /> // só começa a buscar depois de user
}
```

**Certo:**

```ts
const [user, orders, settings] = await Promise.all([
  getUser(id),
  getOrders(id),
  getSettings(id),
])
```

```tsx
function Page({ id }: Props) {
  const user = useUser(id)
  const orders = useOrders(id) // as duas queries começam no mesmo render
}
```

Quando só parte depende de outra, comece cedo e espere tarde: crie as promises primeiro e faça `await` só onde o valor é usado. Para prefetch de rota, use o loader do router ou `queryClient.prefetchQuery`.
