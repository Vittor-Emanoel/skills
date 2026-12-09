---
title: Variáveis de ambiente validadas com zod na inicialização
impact: CRITICAL
tags: env, zod
---

## Env validado

`process.env` é lido num único arquivo (`config/env.ts`), validado com zod uma vez ao subir, e o resto do código importa o objeto tipado. Aplicação com configuração faltando falha no boot, com mensagem clara, e não na primeira requisição.

**Errado:**

```ts
const port = Number(process.env.PORT) || 3000
const url = process.env.DATABASE_URL!
await redis.connect(process.env.REDIS_URL as string)
```

**Certo:**

```ts
import { z } from 'zod'

const schema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().int().positive().default(3333),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url(),
  OPENSEARCH_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
})

const parsed = schema.safeParse(process.env)
if (!parsed.success) {
  console.error(parsed.error.flatten().fieldErrors)
  process.exit(1)
}

export const env = parsed.data
```

`process.env` fora de `config/env.ts` é erro. Variável nova entra no schema, no `.env.example` e no `docker-compose`. Nunca logue segredos.
