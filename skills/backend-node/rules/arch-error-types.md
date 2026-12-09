---
title: Erros de negócio tipados, exceção só para o inesperado
impact: HIGH
tags: errors
---

## Erros tipados

Falha esperada (não encontrado, conflito, regra violada) é um erro tipado de aplicação com `code` estável, lançado do handler e traduzido para HTTP em um único lugar. `throw new Error('texto')` solto e `reply.status(...)` espalhado escondem o contrato.

**Errado:**

```ts
if (!order) return reply.status(404).send({ message: 'Order not found' })
throw new Error('order is shipped')
```

**Certo:**

```ts
export class AppError extends Error {
  constructor(readonly code: string, readonly status: number) {
    super(code)
  }
}
export class NotFoundError extends AppError {
  constructor(code: string) { super(code, 404) }
}
export class ConflictError extends AppError {
  constructor(code: string) { super(code, 409) }
}

if (!order) throw new NotFoundError('order_not_found')
if (order.status === 'shipped') throw new ConflictError('order_already_shipped')
```

O `code` é uma chave estável em inglês (`order_not_found`) que o frontend traduz via i18n; a mensagem humana não faz parte do contrato.
