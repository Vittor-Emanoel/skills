---
title: Circuit breaker para parar de insistir num serviço fora do ar
impact: CRITICAL
tags: circuit-breaker, resilience, availability
---

## Circuit breaker

Quando o provedor está fora, cada chamada espera o timeout inteiro e faz todos os retries, consumindo threads, conexões e cota. O circuit breaker abre depois de uma taxa de falha e passa a falhar na hora (`BrokenCircuitException`) durante um intervalo, dando tempo para o serviço voltar.

**Errado:**

```csharp
services.AddHttpClient<IPartnerClient, PartnerClient>()
    .AddResilienceHandler("partner", builder =>
    {
        builder.AddRetry(new HttpRetryStrategyOptions { MaxRetryAttempts = 10 });
    });
```

**Certo:**

```csharp
services.AddHttpClient<IPartnerClient, PartnerClient>()
    .AddStandardResilienceHandler(options =>
    {
        options.CircuitBreaker.FailureRatio = 0.5;
        options.CircuitBreaker.MinimumThroughput = 10;
        options.CircuitBreaker.SamplingDuration = TimeSpan.FromSeconds(30);
        options.CircuitBreaker.BreakDuration = TimeSpan.FromSeconds(30);
    });
```

```csharp
catch (BrokenCircuitException)
{
    return IntegrationErrors.PartnerUnavailable;
}
```

Cada provedor tem seu próprio cliente e, portanto, seu próprio circuito: um parceiro fora não derruba as chamadas para outro. Circuito aberto é falha transitória para o job (`retry-long-delays-in-jobs`), que tenta de novo mais tarde. Logue a abertura e o fechamento do circuito.
