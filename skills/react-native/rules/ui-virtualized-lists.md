---
title: Listas longas com FlatList/FlashList, nunca map dentro de ScrollView
impact: CRITICAL
tags: list, performance
---

## Listas virtualizadas

Lista de tamanho variável usa `FlatList` (ou `FlashList` quando o projeto já usa). `items.map` dentro de `ScrollView` monta todos os itens de uma vez e estoura memória e tempo de render. `keyExtractor` devolve o id estável, nunca o índice.

**Errado:**

```tsx
<ScrollView>
  {orders.map((order, index) => (
    <OrderRow key={index} order={order} />
  ))}
</ScrollView>
```

**Certo:**

```tsx
<FlatList
  data={orders}
  keyExtractor={(order) => order.id}
  renderItem={({ item }) => <OrderRow order={item} />}
  onEndReached={fetchNextPage}
  ListEmptyComponent={<EmptyOrders />}
/>
```

`ScrollView` fica para conteúdo curto e fixo. Para paginação use `onEndReached` com a query infinita (`data-tanstack-query`).
