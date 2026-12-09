---
title: switch em union termina com check de never
impact: CRITICAL
tags: typescript, exhaustiveness, never
---

## Switch exaustivo

Quando um membro novo é adicionado à union, o compilador deve apontar cada lugar que precisa tratar o caso. Um `default` genérico engole o caso novo em silêncio.

**Errado:**

```ts
function label(status: Status) {
  switch (status) {
    case 'pending': return 'Pendente'
    case 'paid': return 'Pago'
    default: return ''
  }
}
```

**Certo:**

```ts
function label(status: Status): string {
  switch (status) {
    case 'pending': return 'Pendente'
    case 'paid': return 'Pago'
    case 'canceled': return 'Cancelado'
    default: {
      const _exhaustive: never = status
      throw new Error(`Status não tratado: ${_exhaustive}`)
    }
  }
}
```

Para mapeamento simples de valor, `Record<Status, T>` com `satisfies` dá a mesma garantia com menos código (ver `ts-literal-unions`).
