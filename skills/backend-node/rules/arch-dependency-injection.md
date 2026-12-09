---
title: Dependências injetadas em factory, composição na raiz
impact: HIGH
tags: di, testing
---

## Injeção de dependência

Handlers e repositories recebem o que precisam por parâmetro (factory function que recebe `deps`). Quem monta tudo é a raiz de composição (`app.ts`). Importar um singleton de banco, redis ou cliente HTTP direto dentro do handler impede trocar a implementação e testar.

**Errado:**

```ts
import { db } from '../../shared/db'
import { redis } from '../../shared/cache'

export async function createOrder(body: CreateOrderBody) {
  const customer = await db.query.customers.findFirst(...)
  await redis.del('orders')
}
```

**Certo:**

```ts
type Deps = { orders: OrderRepository; customers: CustomerRepository; clock: Clock }

export const makeCreateOrder = ({ orders, customers, clock }: Deps) => async (body: CreateOrderBody) => {
  const customer = await customers.findById(body.customerId)
  if (!customer) throw new NotFoundError('customer_not_found')
  return orders.create({ customerId: customer.id, items: body.items, createdAt: clock.now() })
}
```

```ts
const createOrder = makeCreateOrder({ orders: makeOrderRepository(db), customers: makeCustomerRepository(db), clock })
app.register(createOrderRoute, { createOrder })
```

Use o mecanismo de DI que o projeto já tem (decorators do Fastify, awilix, tsyringe); sem nenhum, factory function basta. Princípios SOLID valem: handler depende de interface (tipo), não de implementação.
