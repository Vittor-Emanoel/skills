---
title: Backoff exponencial com jitter, delays em segundos, respeitando Retry-After
impact: CRITICAL
tags: retry, backoff, jitter, retry-after
---

## Backoff com jitter

Delay fixo entre tentativas faz todos os clientes que falharam juntos tentarem de novo juntos, e o serviço que estava se recuperando cai outra vez. Use backoff exponencial com jitter (variação aleatória), começando em segundos e com poucas tentativas (2 a 4). Quando o provedor manda `Retry-After` num 429 ou 503, o tempo dele vale mais do que o seu cálculo.

**Errado:**

```csharp
.WaitAndRetryAsync(retryCount: 5, sleepDurationProvider: _ => TimeSpan.FromMinutes(1));
.WaitAndRetryAsync(retryCount: 10, sleepDurationProvider: _ => TimeSpan.FromMilliseconds(100));
```

**Certo:**

```csharp
options.Retry.MaxRetryAttempts = 3;
options.Retry.BackoffType = DelayBackoffType.Exponential;
options.Retry.UseJitter = true;
options.Retry.Delay = TimeSpan.FromSeconds(2);
options.Retry.MaxDelay = TimeSpan.FromSeconds(15);
options.Retry.ShouldRetryAfterHeader = true;
```

A soma dos delays e das tentativas precisa caber no timeout total (`limit-timeouts`). Se o `Retry-After` pedir mais tempo do que o timeout total permite, a chamada falha e o reprocessamento vira job (`retry-long-delays-in-jobs`).
