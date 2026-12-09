---
title: Componentes definidos no nível do módulo
impact: HIGH
tags: components, re-render, state
---

## Componentes no nível do módulo

Um componente declarado dentro de outro é uma função nova a cada render. O React o vê como outro tipo, desmonta e remonta a subárvore, e perde state, foco e animação de cada filho.

**Errado:**

```tsx
function OrderList({ orders }: Props) {
  function Row({ order }: { order: Order }) {
    return <li>{order.id}</li>
  }
  return <ul>{orders.map((o) => <Row key={o.id} order={o} />)}</ul>
}
```

**Certo:**

```tsx
function OrderRow({ order }: { order: Order }) {
  return <li>{order.id}</li>
}

export function OrderList({ orders }: Props) {
  return <ul>{orders.map((o) => <OrderRow key={o.id} order={o} />)}</ul>
}
```

Se o filho precisa de valores do pai, passe por props. Funções de render (`renderItem={...}`) e JSX em variável dentro do componente são aceitáveis: não são tipos de componente.
