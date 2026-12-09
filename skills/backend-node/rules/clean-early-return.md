---
title: Early return
impact: HIGH
tags: readability
---

## Early return

Trate as falhas primeiro e retorne. O caminho feliz fica no nível zero de indentação.

**Errado:**

```ts
if (order) {
  if (order.status === 'pending') {
    await pay(order)
    return order
  }
  throw new ConflictError('order_not_pending')
}
throw new NotFoundError('order_not_found')
```

**Certo:**

```ts
if (!order) throw new NotFoundError('order_not_found')
if (order.status !== 'pending') throw new ConflictError('order_not_pending')

await pay(order)
return order
```
