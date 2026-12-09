---
title: Respeite a cota do provedor com limite de concorrência e de taxa
impact: CRITICAL
tags: rate-limit, concurrency, throttling, hangfire
---

## Limites do provedor

Toda API externa tem limite (requisições por segundo, por minuto ou simultâneas). Disparar tudo de uma vez gera 429 em cascata, retries que pioram o problema e, em alguns provedores, bloqueio da conta. Descubra o limite no contrato e controle o envio do seu lado.

**Errado:**

```csharp
await Task.WhenAll(contacts.Select(c => client.PostAsJsonAsync("messages", c, ct)));

foreach (var contact in contacts)
    jobs.Enqueue<SendMessageJob>(job => job.RunAsync(contact.Id, CancellationToken.None));
```

O primeiro dispara milhares de requisições simultâneas; o segundo enfileira tudo numa fila com dezenas de workers, que fazem o mesmo.

**Certo, limitando no cliente:**

```csharp
services.AddHttpClient<IMessagingClient, MessagingClient>()
    .AddResilienceHandler("messaging", builder =>
    {
        builder.AddConcurrencyLimiter(permitLimit: 10, queueLimit: 100);
        builder.AddRetry(new HttpRetryStrategyOptions
        {
            MaxRetryAttempts = 3,
            BackoffType = DelayBackoffType.Exponential,
            UseJitter = true,
            ShouldRetryAfterHeader = true,
        });
        builder.AddTimeout(TimeSpan.FromSeconds(10));
    });
```

**Certo, limitando pela fila:**

```csharp
services.AddHangfireServer(options =>
{
    options.ServerName = "integrations";
    options.Queues = ["integrations"];
    options.WorkerCount = 5;
});
```

Para envio em massa, processe em lotes do tamanho que a API aceita (endpoint de bulk, quando existir). O limite de concorrência no cliente vale por instância: com várias réplicas da aplicação, divida a cota entre elas ou use um limitador distribuído (Redis). Um 429 com `Retry-After` é respeitado, nunca ignorado.
