---
title: Operações atômicas e seguras sob concorrência
impact: CRITICAL
tags: concurrency, transactions
---

## Atomicidade

Ler, decidir e gravar em passos separados deixa a concorrência corromper o dado. Faça a checagem e a escrita juntas, dentro de uma transação, com UPDATE condicional ou lock, e confira o número de linhas afetadas.

**Errado:**

```ts
const product = await products.findById(id)
if (product.stock < quantity) throw new ConflictError('out_of_stock')
await products.setStock(id, product.stock - quantity)
```

**Certo:**

```ts
const [updated] = await tx
  .update(products)
  .set({ stock: sql`${products.stock} - ${quantity}` })
  .where(and(eq(products.id, id), gte(products.stock, quantity)))
  .returning({ id: products.id })

if (!updated) throw new ConflictError('out_of_stock')
```

Para criação idempotente use constraint única + `onConflictDoNothing` (PostgreSQL) ou `onDuplicateKeyUpdate` (MariaDB). Efeitos externos (e-mail, fila, webhook, cache) acontecem depois do commit, nunca dentro da transação.
