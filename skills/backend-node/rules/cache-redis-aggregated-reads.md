---
title: Redis para leituras que juntam várias consultas
impact: HIGH
tags: redis, cache
---

## Cache com Redis

Cache entra quando uma leitura precisa de várias consultas (ou de uma consulta cara) e é lida muito mais do que escrita. Leitura simples por chave primária não ganha cache. Toda chave tem prefixo, TTL e dono da invalidação; cache nunca é fonte da verdade e o sistema funciona (mais lento) se o Redis cair.

**Errado:**

```ts
const cached = await redis.get('dashboard')
if (cached) return JSON.parse(cached)
const data = await buildDashboard()
await redis.set('dashboard', JSON.stringify(data))
```

**Certo:**

```ts
export const makeCached = (redis: Redis) => async <T>(key: string, ttlSeconds: number, load: () => Promise<T>): Promise<T> => {
  const hit = await redis.get(key).catch(() => null)
  if (hit) return JSON.parse(hit) as T

  const value = await load()
  await redis.set(key, JSON.stringify(value), 'EX', ttlSeconds).catch(() => undefined)
  return value
}

const dashboard = await cached(`dashboard:${tenantId}:v1`, 60, () => buildDashboard(tenantId))
```

A chave inclui tenant/escopo e versão do formato (`:v1`). Invalide (`del`) depois do commit da escrita que afeta o dado (`data-after-commit-effects`). Evite `KEYS`; use `SCAN` ou chaves previsíveis. Proteja leitura muito concorrente de uma chave expirada (stampede) com TTL com jitter ou lock curto.
