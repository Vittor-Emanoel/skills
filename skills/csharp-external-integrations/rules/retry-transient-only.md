---
title: Retry só para falha transitória
impact: CRITICAL
tags: retry, http-status, errors
---

## Só falha transitória

Retry só faz sentido quando a próxima tentativa pode dar certo: 5xx, 408 (Request Timeout), 429 (Too Many Requests), `HttpRequestException` (rede) e timeout da tentativa (`TimeoutRejectedException`). Esse já é o conjunto padrão do resilience handler. Erro 4xx de contrato (400, 401, 403, 404, 409, 422) vai falhar igual em todas as tentativas: retry só gasta cota e atrasa o erro.

**Errado:**

```csharp
builder.AddRetry(new HttpRetryStrategyOptions
{
    ShouldHandle = args => ValueTask.FromResult(args.Outcome.Result?.IsSuccessStatusCode == false),
});
```

**Certo:**

```csharp
builder.AddRetry(new HttpRetryStrategyOptions
{
    MaxRetryAttempts = 3,
    BackoffType = DelayBackoffType.Exponential,
    UseJitter = true,
});
```

Use o `ShouldHandle` padrão. Customize só para incluir um caso que o provedor documenta como transitório (ex.: um 409 específico de "recurso bloqueado, tente de novo") ou para tirar um 5xx que ele documenta como definitivo, sempre com o motivo no nome da regra. 401 com token expirado não é retry: é renovar o token num `DelegatingHandler` e repetir uma vez.
