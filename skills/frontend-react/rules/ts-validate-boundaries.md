---
title: Dado externo passa por schema zod; o tipo vem de z.infer
impact: CRITICAL
tags: typescript, zod, validation, api
---

## Dado externo passa por schema zod

Resposta de API, `localStorage`, query string, `postMessage` e env vars chegam sem garantia de formato. Valide na fronteira com um schema e derive o tipo dele, assim o tipo e a validação nunca divergem.

**Errado:**

```ts
interface Order { id: string; total: number; status: string }

async function getOrders(): Promise<Order[]> {
  const res = await fetch('/api/orders')
  return res.json()
}
```

**Certo:**

```ts
export const OrderSchema = z.object({
  id: z.string(),
  total: z.number(),
  status: z.enum(['pending', 'paid', 'canceled']),
})
export type Order = z.infer<typeof OrderSchema>

async function getOrders(): Promise<Order[]> {
  const res = await fetch('/api/orders')
  if (!res.ok) throw new Error(`GET /api/orders: ${res.status}`)
  return z.array(OrderSchema).parse(await res.json())
}
```

Valide uma vez, na camada de API (`features/<x>/api.ts`). Componentes recebem dado já tipado. Se o projeto gera tipos do OpenAPI, use os gerados e não escreva interface à mão.
