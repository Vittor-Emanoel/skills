---
title: Handler não chama outro handler nem Send
impact: HIGH
tags: cqrs, mediatr, coupling
---

## Um handler por caso de uso

Um handler é a transação inteira de um caso de uso. Chamar `sender.Send` de dentro de um handler esconde o fluxo, abre várias transações e duplica validação e logging do pipeline. Lógica compartilhada entre casos de uso vai para a entidade, um domain service ou uma strategy.

**Errado:**

```csharp
public async Task<Result> Handle(CheckoutCommand request, CancellationToken ct)
{
    var order = await sender.Send(new CreateOrderCommand(request.CustomerId, request.Items), ct);
    await sender.Send(new ReserveStockCommand(order.Value), ct);
    await sender.Send(new SendConfirmationEmailCommand(order.Value), ct);
    return Result.Success();
}
```

**Certo:**

```csharp
public async Task<Result<Guid>> Handle(CheckoutCommand request, CancellationToken ct)
{
    var order = Order.Create(request.CustomerId, request.Items, clock.UtcNow);
    if (order.IsFailure)
        return order.Error;

    var reservation = await stock.ReserveAsync(order.Value.Items, ct);
    if (reservation.IsFailure)
        return reservation.Error;

    orders.Add(order.Value);
    await unitOfWork.CommitAsync(ct);

    jobs.Enqueue<SendOrderConfirmationJob>(job => job.RunAsync(order.Value.Id, CancellationToken.None));
    return order.Value.Id;
}
```

Efeito colateral que não precisa estar na mesma transação (e-mail, integração) vira domain event com `INotification` publicado depois do commit, ou job do Hangfire (`job-thin-dispatch`).
