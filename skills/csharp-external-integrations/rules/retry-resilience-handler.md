---
title: Um único resilience handler por cliente, com Microsoft.Extensions.Http.Resilience
impact: CRITICAL
tags: retry, polly, resilience, httpclient
---

## Resilience handler

Configure a resiliência no `IHttpClientBuilder` com `Microsoft.Extensions.Http.Resilience`. Comece por `AddStandardResilienceHandler` (rate limiter, timeout total, retry, circuit breaker e timeout por tentativa, nessa ordem) e ajuste as opções para o contrato da API. Use `AddResilienceHandler` quando precisar de um pipeline diferente.

Cada cliente tem um único handler. Empilhar handlers multiplica as tentativas (3 retries externos × 3 internos = 16 chamadas) e mistura timeouts.

**Errado:**

```csharp
services.AddHttpClient("ExternalIntegrationSender")
    .AddPolicyHandler(
        HttpPolicyExtensions
            .HandleTransientHttpError()
            .OrResult(r => (int)r.StatusCode == 500)
            .WaitAndRetryAsync(
                retryCount: 5,
                sleepDurationProvider: _ => TimeSpan.FromMinutes(1)))
    .AddStandardResilienceHandler();
```

Usa o pacote obsoleto, repete o 500 que `HandleTransientHttpError` já cobre, espera um minuto fixo entre tentativas, segura o request por até cinco minutos (e o `HttpClient.Timeout` padrão de 100s corta antes) e empilha dois handlers.

**Certo:**

```csharp
services.AddHttpClient<IExternalIntegrationSender, ExternalIntegrationSender>((provider, client) =>
    {
        var options = provider.GetRequiredService<IOptions<ExternalIntegrationOptions>>().Value;
        client.BaseAddress = options.BaseUrl;
        client.Timeout = Timeout.InfiniteTimeSpan;
    })
    .AddStandardResilienceHandler(options =>
    {
        options.Retry.MaxRetryAttempts = 3;
        options.Retry.BackoffType = DelayBackoffType.Exponential;
        options.Retry.UseJitter = true;
        options.Retry.Delay = TimeSpan.FromSeconds(2);
        options.Retry.DisableForUnsafeHttpMethods();

        options.AttemptTimeout.Timeout = TimeSpan.FromSeconds(10);
        options.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(60);

        options.CircuitBreaker.SamplingDuration = TimeSpan.FromSeconds(30);
        options.CircuitBreaker.FailureRatio = 0.5;
        options.CircuitBreaker.MinimumThroughput = 10;
    });
```

Se a integração precisa de tentativas espaçadas em minutos, isso é outro mecanismo: `retry-long-delays-in-jobs`. Os valores vêm do contrato do provedor e ficam em options (`client-options-validated`) quando variam por ambiente. Para trocar o handler padrão de um cliente, chame `RemoveAllResilienceHandlers()` antes de adicionar o novo.
