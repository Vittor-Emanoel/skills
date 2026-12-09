---
title: Mudanças retrocompatíveis
impact: CRITICAL
tags: compatibility, api
---

## Retrocompatibilidade

Toda mudança precisa funcionar com a versão anterior ainda em produção (deploy gradual, clientes mobile antigos, jobs já enfileirados). Campo novo na resposta é aditivo; campo obrigatório novo no body ganha default; remoção vira deprecação e só sai depois. No banco use expand/contract: adicionar, migrar dados, trocar o código, só então remover.

**Errado:**

```ts
export const createOrderBody = z.object({ customerId: z.string().uuid(), channel: z.enum(['web', 'app']) })
```

```sql
ALTER TABLE orders RENAME COLUMN total TO amount;
```

**Certo:**

```ts
export const createOrderBody = z.object({ customerId: z.string().uuid(), channel: z.enum(['web', 'app']).default('web') })
```

```sql
ALTER TABLE orders ADD COLUMN amount numeric;
```

Payload de job/fila enfileirado antes do deploy precisa ser lido pelo código novo: aceite o formato antigo até a fila esvaziar.
