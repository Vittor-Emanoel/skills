---
title: Itens de lista estáveis: renderItem leve e componente memoizado
impact: HIGH
tags: performance, list
---

## Itens de lista estáveis

Dentro de listas o que importa é não re-renderizar linhas sem mudança: componente da linha com `memo`, callbacks e dados estáveis, nada de função anônima criada para cada item carregando objeto novo.

**Errado:**

```tsx
<FlatList
  data={orders}
  renderItem={({ item }) => (
    <OrderRow order={item} style={{ margin: 8 }} onPress={() => open({ ...item })} />
  )}
/>
```

**Certo:**

```tsx
const OrderRow = memo(({ order, onOpen }: OrderRowProps) => (
  <Pressable className="m-2" onPress={() => onOpen(order.id)}>
    <Text>{order.title}</Text>
  </Pressable>
))

const onOpen = useCallback((id: string) => router.push(`/orders/${id}`), [router])

<FlatList data={orders} keyExtractor={(o) => o.id} renderItem={({ item }) => <OrderRow order={item} onOpen={onOpen} />} />
```

Passe o `id` para o callback em vez de criar closure com o objeto. Se o projeto usa React Compiler, ele cuida de `memo`/`useCallback`: siga o projeto e não duplique. Meça antes de otimizar o que não é lista.
