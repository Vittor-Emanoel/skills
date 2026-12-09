---
title: Validação na borda com schema zod e hooks reutilizáveis
impact: CRITICAL
tags: fastify, zod, validation
---

## Validação na borda

Body, query, params, headers e resposta são validados por schema zod registrado na rota (`fastify-type-provider-zod`). Validação transversal (autenticação, tenant, permissão, rate limit) fica em hooks `preHandler` reutilizáveis aplicados por rota ou por plugin, não repetida dentro dos handlers. O handler já recebe dados tipados e válidos.

**Errado:**

```ts
app.post('/orders', async (req, reply) => {
  if (!req.body.customerId || typeof req.body.customerId !== 'string') return reply.status(400).send()
  const token = req.headers.authorization?.split(' ')[1]
  if (!token) return reply.status(401).send()
})
```

**Certo:**

```ts
app.setValidatorCompiler(validatorCompiler)
app.setSerializerCompiler(serializerCompiler)

export const requireAuth: preHandlerHookHandler = async (req) => {
  const user = await verifyToken(req.headers.authorization)
  if (!user) throw new UnauthorizedError('invalid_token')
  req.user = user
}

app.post('/orders', {
  preHandler: [requireAuth, requireTenant],
  schema: { body: createOrderBody, response: { 201: createOrderResponse } },
}, handler)
```

Regra de negócio (saldo, estado, unicidade) não é validação de schema: fica no handler ou na entidade. O schema valida forma, tipo e limites.
