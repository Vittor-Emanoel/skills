---
title: await em toda a cadeia, CancellationToken repassado
impact: MEDIUM
tags: async, cancellation, performance
---

## Async de ponta a ponta

Código que faz I/O é `async` do controller até o driver. `.Result`, `.Wait()` e `GetAwaiter().GetResult()` bloqueiam threads do pool e podem travar sob carga. `async void` engole exceções. Todo método async recebe e repassa o `CancellationToken`, para que um request cancelado pare o trabalho no banco.

**Errado:**

```csharp
public Order Get(Guid id) => orders.GetByIdAsync(id, default).Result;

public async void Notify(Order order) => await email.SendAsync(order);

public async Task<Result> Handle(PayOrderCommand request, CancellationToken ct)
{
    var order = await orders.GetByIdAsync(request.Id, CancellationToken.None);
    await Task.Run(() => gateway.Charge(order));
}
```

**Certo:**

```csharp
public async Task<Result> Handle(PayOrderCommand request, CancellationToken ct)
{
    var order = await orders.GetByIdAsync(request.Id, ct);
    if (order is null)
        return OrderErrors.NotFound;

    var charge = await gateway.ChargeAsync(order.Total, ct);
    ...
}
```

O token é o último parâmetro e se chama `ct` ou `cancellationToken`, conforme o projeto. Chamadas independentes rodam juntas com `Task.WhenAll`, mas nunca duas operações ao mesmo tempo na mesma conexão/transação. `Task.Run` não serve para "deixar async" uma chamada síncrona em código ASP.NET.
