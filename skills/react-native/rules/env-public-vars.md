---
title: Variáveis EXPO_PUBLIC são públicas: nada de segredo no app
impact: CRITICAL
tags: env, security
---

## Env no app

Tudo que entra no bundle do app é legível por quem baixar o app. `EXPO_PUBLIC_*` serve para URL de API e chaves públicas; chave secreta, token de serviço e credencial de banco ficam no backend. Valide as variáveis com zod num único arquivo.

**Errado:**

```ts
const stripeSecret = process.env.EXPO_PUBLIC_STRIPE_SECRET_KEY
const url = process.env.EXPO_PUBLIC_API_URL!
```

**Certo:**

```ts
const schema = z.object({
  EXPO_PUBLIC_API_URL: z.string().url(),
  EXPO_PUBLIC_SENTRY_DSN: z.string().url().optional(),
})

export const env = schema.parse({
  EXPO_PUBLIC_API_URL: process.env.EXPO_PUBLIC_API_URL,
  EXPO_PUBLIC_SENTRY_DSN: process.env.EXPO_PUBLIC_SENTRY_DSN,
})
```

No Expo cada variável é lida de forma estática (`process.env.EXPO_PUBLIC_X`), então liste cada uma, sem iterar sobre `process.env`.
