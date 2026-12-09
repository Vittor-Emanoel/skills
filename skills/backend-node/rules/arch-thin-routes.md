---
title: Rota só roteia; regra fica no handler do caso de uso
impact: CRITICAL
tags: fastify, architecture
---

## Rotas finas

A rota declara método, path, schema e hooks, e chama o handler do caso de uso. Regra de negócio, SQL e try/catch não ficam na rota.

**Errado:**

```ts
app.post('/orders', async (req, reply) => {
  try {
    const { rows } = await pool.query('SELECT * FROM customers WHERE id = $1', [req.body.customerId])
    if (!rows[0]) return reply.status(404).send({ message: 'not found' })
    await pool.query('INSERT INTO orders ...')
    return reply.send({ ok: true })
  } catch (e) {
    return reply.status(500).send({ message: e.message })
  }
})
```

**Certo:**

```ts
export const createOrderRoute: FastifyPluginAsyncZod<{ createOrder: CreateOrder }> = async (app, { createOrder }) => {
  app.post('/orders', { schema: { body: createOrderBody, response: { 201: createOrderResponse } } }, async (req, reply) => {
    const order = await createOrder(req.body)
    return reply.status(201).send(order)
  })
}
```

Erros viram resposta HTTP no error handler global (`http-error-handler`). A resposta usa o schema de `response` e nunca devolve a linha crua do banco.
