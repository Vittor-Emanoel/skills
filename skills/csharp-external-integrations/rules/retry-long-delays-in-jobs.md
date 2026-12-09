---
title: Retry de minutos ou horas é do Hangfire, não do pipeline HTTP
impact: CRITICAL
tags: retry, hangfire, jobs, delivery
---

## Retry longo em job

O retry do resilience handler acontece dentro da mesma chamada: o request do usuário ou o worker fica parado esperando. Serve para falhas de segundos. Quando a integração precisa insistir por minutos ou horas (webhook de cliente fora do ar, parceiro em manutenção), a tentativa vira um job do Hangfire. O job guarda o estado no storage, sobrevive a deploy e restart, aparece no dashboard e não segura thread.

**Errado:**

```csharp
services.AddHttpClient("ExternalIntegrationSender")
    .AddPolicyHandler(HttpPolicyExtensions
        .HandleTransientHttpError()
        .WaitAndRetryAsync(5, _ => TimeSpan.FromMinutes(1)));

[HttpPost("integrations/{id}/send")]
public async Task<IActionResult> Send(Guid id, CancellationToken ct)
{
    await sender.SendAsync(id, ct);
    return NoContent();
}
```

**Certo:**

```csharp
services.AddHttpClient<IExternalIntegrationSender, ExternalIntegrationSender>()
    .AddStandardResilienceHandler(options =>
    {
        options.Retry.MaxRetryAttempts = 2;
        options.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(30);
    });
```

```csharp
public sealed class SendExternalIntegrationJob(ISender sender)
{
    [Queue("integrations")]
    [AutomaticRetry(Attempts = 5, DelaysInSeconds = new[] { 60, 300, 900, 3600, 7200 }, OnAttemptsExceeded = AttemptsExceededAction.Fail)]
    public async Task RunAsync(Guid executionId, CancellationToken ct)
    {
        var result = await sender.Send(new SendExternalIntegrationCommand(executionId), ct);
        if (result.IsFailure && result.Error!.Type == ErrorType.Failure)
            throw new IntegrationFailedException(result.Error);
    }
}
```

```csharp
jobs.Enqueue<SendExternalIntegrationJob>(job => job.RunAsync(execution.Id, CancellationToken.None));
return Accepted();
```

O handler HTTP cobre o soluço curto; o job cobre a indisponibilidade longa. O job é idempotente, registra cada tentativa (status, código HTTP, duração) e, ao esgotar as tentativas, marca a execução como falha para alguém agir. O endpoint que dispara responde `202 Accepted` em vez de esperar a entrega.
