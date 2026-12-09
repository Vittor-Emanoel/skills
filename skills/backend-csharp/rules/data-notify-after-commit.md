---
title: Notificação SignalR e efeitos externos só depois do commit
impact: HIGH
tags: signalr, transactions, side-effects, events
---

## Notificar depois do commit

Nunca dispare notificação do SignalR (nem e-mail, webhook ou mensagem) dentro de uma transação. Se a transação falhar ou fizer rollback depois do envio, o cliente já recebeu um evento de algo que não aconteceu. E a chamada de rede segura a transação aberta, prendendo locks no banco.

**Errado:**

```csharp
using (var transaction = await unitOfWork.BeginTransactionAsync(ct))
{
    order.MarkAsPaid(clock.UtcNow);
    await hub.Clients.Group($"customer:{order.CustomerId}").SendAsync("OrderPaid", order.Id, ct);
    await unitOfWork.CommitAsync(ct);
    await transaction.CommitAsync(ct);
}
```

**Certo:**

```csharp
var payment = order.MarkAsPaid(clock.UtcNow);
if (payment.IsFailure)
    return payment.Error;

await unitOfWork.CommitAsync(ct);

await notifier.OrderPaidAsync(order.CustomerId, order.Id, ct);
return Result.Success();
```

```csharp
public interface IOrderNotifier
{
    Task OrderPaidAsync(Guid customerId, Guid orderId, CancellationToken ct);
}

internal sealed class SignalROrderNotifier(IHubContext<OrdersHub, IOrdersClient> hub) : IOrderNotifier
{
    public Task OrderPaidAsync(Guid customerId, Guid orderId, CancellationToken ct) =>
        hub.Clients.Group($"customer:{customerId}").OrderPaid(orderId);
}
```

A notificação passa por uma interface da `Application` (`IOrderNotifier`), e o `IHubContext` só aparece em `Infrastructure`/`Api`. Use hub fortemente tipado (`Hub<IOrdersClient>`). Se a notificação não pode se perder, publique um domain event depois do commit ou enfileire um job (outbox), em vez de chamar o hub direto. Falha ao notificar é logada e não desfaz o caso de uso.
