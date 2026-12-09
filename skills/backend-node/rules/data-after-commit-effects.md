---
title: Efeitos externos só depois do commit
impact: HIGH
tags: transactions, events
---

## Depois do commit

Notificação em tempo real, e-mail, publicação em fila, invalidação de cache e indexação no OpenSearch acontecem depois que a transação confirmou. Se disparar dentro e a transação fizer rollback, o mundo externo viu algo que não aconteceu; e a chamada de rede segura locks no banco.

**Errado:**

```ts
await db.transaction(async (tx) => {
  const order = await makeOrderRepository(tx).create(data)
  await events.publish('order.created', order)
  await cache.del('orders:list')
  return order
})
```

**Certo:**

```ts
const order = await db.transaction((tx) => makeOrderRepository(tx).create(data))

await events.publish('order.created', order)
await cache.del('orders:list')
return order
```

Se o efeito não pode se perder, grave-o numa tabela outbox na mesma transação e processe depois do commit.
