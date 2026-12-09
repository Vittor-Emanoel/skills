---
title: Repository por agregado, transação decidida pelo caso de uso
impact: HIGH
tags: repository, unit-of-work, drizzle
---

## Repository e transação

Cada agregado tem um repository com métodos de intenção (`findById`, `create`, `markPaid`), recebendo o executor do Drizzle (`db` ou `tx`). A transação é decisão do caso de uso: ele abre `db.transaction` uma vez e passa `tx` aos repositories, de modo que tudo é confirmado junto ou nada. Repository genérico (`BaseRepository<T>`) e repository que abre a própria transação criam commits parciais.

**Errado:**

```ts
export const makeOrderRepository = () => ({
  async create(order: NewOrder) {
    return db.transaction(async (tx) => tx.insert(orders).values(order))
  },
})
```

**Certo:**

```ts
export const makeOrderRepository = (executor: Executor) => ({
  findById: (id: string) => executor.query.orders.findFirst({ where: eq(orders.id, id) }),
  create: (order: NewOrder) => executor.insert(orders).values(order).returning().then(([row]) => row),
})

export const makeCreateOrder = ({ db }: Deps) => (body: CreateOrderBody) =>
  db.transaction(async (tx) => {
    const created = await makeOrderRepository(tx).create(...)
    await makeStockRepository(tx).reserve(...)
    return created
  })
```

Consultas de leitura para tela/listagem podem ser funções próprias do slice que projetam direto no DTO de resposta; nunca devolva a linha crua do banco para o cliente.
