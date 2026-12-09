---
title: Job pode rodar de novo sem efeito duplicado
impact: MEDIUM
tags: hangfire, idempotency, retries
---

## Job idempotente

O Hangfire garante que o job roda *pelo menos* uma vez: retry automático, servidor que reinicia no meio e recorrente que atrasa podem executar o mesmo trabalho de novo. O job checa o estado antes de agir e grava o resultado de forma que uma segunda execução não duplique e-mail, cobrança ou registro.

**Errado:**

```csharp
public async Task<Result> Handle(ChargeSubscriptionCommand request, CancellationToken ct)
{
    var subscription = await subscriptions.GetByIdAsync(request.Id, ct);
    await gateway.ChargeAsync(subscription!.Price, ct);
    subscription.AddPayment(clock.UtcNow);
    await unitOfWork.CommitAsync(ct);
}
```

**Certo:**

```csharp
public async Task<Result> Handle(ChargeSubscriptionCommand request, CancellationToken ct)
{
    var subscription = await subscriptions.GetByIdAsync(request.Id, ct);
    if (subscription is null)
        return SubscriptionErrors.NotFound;

    if (subscription.IsPaidFor(request.Period))
        return Result.Success();

    var charge = await gateway.ChargeAsync(subscription.Price, idempotencyKey: $"{subscription.Id}:{request.Period}", ct);
    if (charge.IsFailure)
        return charge.Error;

    subscription.RegisterPayment(request.Period, charge.Value.Id, clock.UtcNow);
    await unitOfWork.CommitAsync(ct);
    return Result.Success();
}
```

Use chave de idempotência nas integrações externas que suportam, constraint única no banco para o registro que não pode duplicar e `[DisableConcurrentExecution]` em recorrente que não pode rodar em paralelo consigo mesmo.
