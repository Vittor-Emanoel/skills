---
title: Unions de literais e objetos as const no lugar de enum
impact: CRITICAL
tags: typescript, enum, union
---

## Unions de literais e objetos `as const`

`enum` gera código em runtime, tem comportamento estranho com números (mapeamento reverso, aceita qualquer `number`) e não funciona com `erasableSyntaxOnly`/type stripping. Union de string literal faz o mesmo papel sem custo, e um objeto `as const` cobre o caso em que você precisa dos valores em runtime.

**Errado:**

```ts
enum Status { Pending, Paid, Canceled }
```

**Certo:**

```ts
type Status = 'pending' | 'paid' | 'canceled'

// quando precisa iterar ou mapear rótulos
export const STATUS = ['pending', 'paid', 'canceled'] as const
export type Status = (typeof STATUS)[number]

export const STATUS_LABEL = {
  pending: 'Pendente',
  paid: 'Pago',
  canceled: 'Cancelado',
} satisfies Record<Status, string>
```

Com zod, `z.enum(STATUS)` reaproveita a mesma lista.
