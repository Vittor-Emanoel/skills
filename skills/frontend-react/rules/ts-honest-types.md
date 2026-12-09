---
title: Tipos provados, sem as nem ! para calar o compilador
impact: CRITICAL
tags: typescript, type-assertion, non-null
---

## Tipos provados, sem `as` nem `!` para calar o compilador

Um erro de tipo costuma ser um bug real: valor que pode ser `undefined`, formato que não bate. `as` e `!` escondem o erro sem resolver. Prove o tipo com checagem em runtime, early return ou schema.

**Errado:**

```ts
const user = users.find((u) => u.id === id)!
const el = document.getElementById('root') as HTMLDivElement
const data = (await res.json()) as Order[]
const config = {} as Config
```

**Certo:**

```ts
const user = users.find((u) => u.id === id)
if (!user) return <NotFound />

const el = document.getElementById('root')
if (!(el instanceof HTMLDivElement)) throw new Error('#root não encontrado')

const data = OrderListSchema.parse(await res.json())

const config: Config = { apiUrl, timeout: 5000 }
```

Usos aceitos: `as const`, `satisfies` para checar sem alargar o tipo, e asserção em dados de teste. `// @ts-ignore` nunca; `// @ts-expect-error` só com comentário explicando.
