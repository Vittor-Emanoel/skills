---
title: unknown + narrowing no lugar de any
impact: CRITICAL
tags: typescript, any, unknown
---

## unknown + narrowing no lugar de any

`any` desliga o type checker para o valor e para tudo que encosta nele, e o erro só aparece em runtime. Para um valor de tipo desconhecido use `unknown` e estreite com type guard, `instanceof` ou schema.

**Errado:**

```ts
function handleError(err: any) {
  toast.error(err.response.data.message)
}

const payload: any = JSON.parse(raw)
```

**Certo:**

```ts
function handleError(err: unknown) {
  const message = err instanceof Error ? err.message : 'Unexpected error'
  toast.error(message)
}

const payload = PayloadSchema.parse(JSON.parse(raw))
```

Para funções genéricas use generics (`<T>`), não `any`. `catch (e)` já é `unknown` com `useUnknownInCatchVariables`. Se uma lib força `any`, isole numa função tipada e não deixe o `any` vazar.
