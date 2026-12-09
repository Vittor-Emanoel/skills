---
title: Um error handler global
impact: HIGH
tags: fastify, errors
---

## Error handler global

Um único `setErrorHandler` traduz `AppError`, erro de validação do zod e erro inesperado em resposta padronizada. Erro inesperado devolve 500 genérico, loga com contexto e nunca vaza stack ou mensagem interna.

**Errado:**

```ts
catch (e) {
  return reply.status(500).send({ message: e.message, stack: e.stack })
}
```

**Certo:**

```ts
app.setErrorHandler((error, req, reply) => {
  if (hasZodFastifySchemaValidationErrors(error)) {
    return reply.status(400).send({ code: 'validation_error', issues: error.validation })
  }
  if (error instanceof AppError) {
    return reply.status(error.status).send({ code: error.code })
  }
  req.log.error({ err: error }, 'unhandled_error')
  return reply.status(500).send({ code: 'internal_error' })
})
```
