---
title: Timeout por tentativa, timeout total e CancellationToken coerentes entre si
impact: CRITICAL
tags: timeout, cancellation, httpclient
---

## Timeouts coerentes

Existem três relógios numa chamada, e eles precisam fazer sentido juntos:

| Relógio | Onde | Para que |
|---|---|---|
| Timeout por tentativa | `options.AttemptTimeout.Timeout` | Uma tentativa lenta é cortada para dar lugar à próxima |
| Timeout total | `options.TotalRequestTimeout.Timeout` | Limite da chamada inteira, com todas as tentativas e delays |
| `CancellationToken` | Parâmetro do método | O request do usuário ou o job foi cancelado |

`HttpClient.Timeout` (padrão de 100s) envolve o pipeline inteiro e corta tudo sem distinguir tentativa de total. Com resilience handler, desligue-o (`Timeout.InfiniteTimeSpan`) ou deixe-o maior que o timeout total, para que quem decide seja o pipeline.

**Errado:**

```csharp
services.AddHttpClient<IPartnerClient, PartnerClient>(c => c.Timeout = TimeSpan.FromSeconds(5))
    .AddStandardResilienceHandler(options =>
    {
        options.Retry.MaxRetryAttempts = 5;
        options.AttemptTimeout.Timeout = TimeSpan.FromSeconds(30);
    });

var response = await client.GetAsync("orders");
```

`HttpClient.Timeout` de 5s corta antes da primeira tentativa de 30s terminar, as cinco tentativas nunca acontecem e a chamada não recebe o `CancellationToken`.

**Certo:**

```csharp
services.AddHttpClient<IPartnerClient, PartnerClient>(c => c.Timeout = Timeout.InfiniteTimeSpan)
    .AddStandardResilienceHandler(options =>
    {
        options.AttemptTimeout.Timeout = TimeSpan.FromSeconds(10);
        options.Retry.MaxRetryAttempts = 3;
        options.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(45);
        options.CircuitBreaker.SamplingDuration = TimeSpan.FromSeconds(30);
    });

using (var response = await client.GetAsync("orders", ct))
{
    ...
}
```

Regra de bolso: `tentativas × timeout por tentativa + soma dos delays ≤ timeout total`. O `SamplingDuration` do circuit breaker precisa ser pelo menos o dobro do timeout por tentativa (o handler valida isso na inicialização). Em chamada feita dentro de request HTTP, o timeout total fica bem abaixo do que o usuário aceita esperar.
