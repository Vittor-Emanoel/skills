---
title: Job recebe ids e despacha um command
impact: MEDIUM
tags: hangfire, jobs, mediatr
---

## Job fino

O Hangfire serializa os argumentos do job em JSON e guarda no storage. Passar entidade, DTO grande ou conexão ou serviço como argumento gera payload enorme, dado velho quando o job roda e falha de desserialização depois de um deploy. O job recebe ids e valores pequenos, e o trabalho vai para um command do MediatR, para que a regra continue testável e passe pelo mesmo pipeline.

**Errado:**

```csharp
BackgroundJob.Enqueue(() => emailService.SendConfirmation(order, customer, db));

public sealed class SendConfirmationJob(IDbConnection connection, ISmtpClient smtp)
{
    public void Run(Order order)
    {
        var customer = connection.QuerySingle<Customer>("SELECT * FROM customers WHERE id = " + order.CustomerId);
        smtp.Send(...);
        order.ConfirmationSentAt = DateTime.Now;
    }
}
```

**Certo:**

```csharp
public sealed class SendOrderConfirmationJob(ISender sender, ILogger<SendOrderConfirmationJob> logger)
{
    [AutomaticRetry(Attempts = 5)]
    public async Task RunAsync(Guid orderId, CancellationToken ct)
    {
        var result = await sender.Send(new SendOrderConfirmationCommand(orderId), ct);
        if (result.IsSuccess)
            return;

        if (result.Error!.Type == ErrorType.NotFound)
        {
            logger.LogWarning("Order {OrderId} no longer exists, skipping confirmation", orderId);
            return;
        }

        throw new JobFailedException(result.Error);
    }
}
```

```csharp
jobs.Enqueue<SendOrderConfirmationJob>(job => job.RunAsync(order.Id, CancellationToken.None));
```

O Hangfire troca o `CancellationToken.None` pelo token do servidor quando o job roda. Lance exceção só quando quiser retry; erro definitivo (pedido não existe mais) é logado e encerra o job sem retry. Enfileire depois do commit, para o job não rodar antes do dado existir.
