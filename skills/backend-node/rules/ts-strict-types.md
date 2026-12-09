---
title: TypeScript estrito, tipos derivados do zod
impact: HIGH
tags: typescript, zod
---

## Tipos estritos

`strict` ligado, sem `any`, sem `as` para calar o compilador e sem `!` não justificado. O tipo de entrada vem do schema zod com `z.infer`, uma única fonte da verdade; `unknown` + parse na borda em vez de cast.

**Errado:**

```ts
type CreateOrderBody = { customerId: string; items: any[] }
const body = request.body as CreateOrderBody
```

**Certo:**

```ts
export const createOrderBody = z.object({
  customerId: z.string().uuid(),
  items: z.array(z.object({ productId: z.string().uuid(), quantity: z.number().int().positive() })).min(1),
})
export type CreateOrderBody = z.infer<typeof createOrderBody>
```
