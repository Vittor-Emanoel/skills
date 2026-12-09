---
title: Respostas da API validadas com zod na borda
impact: HIGH
tags: zod, api
---

## Borda da API

O app mobile fica instalado em versões antigas e o backend muda. Valide a resposta com zod na função de acesso à API e exponha só o tipo derivado, para que um campo faltando falhe num lugar claro e não como `undefined is not an object` numa tela.

**Errado:**

```ts
export const fetchOrders = async (): Promise<Order[]> => {
  const { data } = await api.get('/orders')
  return data
}
```

**Certo:**

```ts
const orderSchema = z.object({
  id: z.string().uuid(),
  title: z.string(),
  total: z.number(),
  status: z.enum(['pending', 'paid', 'canceled']),
})
export type Order = z.infer<typeof orderSchema>

export const fetchOrders = async () => {
  const { data } = await api.get('/orders')
  return z.array(orderSchema).parse(data)
}
```

Campo novo opcional no schema (`.optional()`) até a API estar em todos os ambientes (`compat-old-app-versions`). Enum aceito pelo app não deve quebrar com valor novo do servidor: use `.catch('unknown')` onde fizer sentido.
