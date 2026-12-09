---
title: Operações atômicas, tudo ou nada e seguras sob concorrência
impact: HIGH
tags: atomicity, transactions, concurrency
---

## Operações atômicas

Cada operação de escrita deixa o sistema num estado válido: ou tudo é aplicado, ou nada. Ler, alterar em memória e gravar (read-modify-write) sem proteção perde atualização quando dois requests rodam ao mesmo tempo, e vários commits num caso de uso deixam dado pela metade se o segundo falhar.

**Errado:**

```csharp
var product = await products.GetByIdAsync(request.ProductId, ct);
if (product!.Stock >= request.Quantity)
{
    product.Stock -= request.Quantity;
    await unitOfWork.CommitAsync(ct);
}

orders.Add(order);
await unitOfWork.CommitAsync(ct);
payments.Add(payment);
await unitOfWork.CommitAsync(ct);
```

**Certo, com concorrência otimista:**

```csharp
builder.Property(p => p.Version).IsRowVersion();

var product = await products.GetByIdAsync(request.ProductId, ct);
if (product is null)
    return ProductErrors.NotFound;

var reservation = product.Reserve(request.Quantity);
if (reservation.IsFailure)
    return reservation.Error;

orders.Add(order);
payments.Add(payment);

try
{
    await unitOfWork.CommitAsync(ct);
}
catch (DbUpdateConcurrencyException)
{
    return ProductErrors.StockChanged;
}
```

**Certo, com update atômico no banco:**

```csharp
const string sql = """
    UPDATE products
    SET stock = stock - @Quantity
    WHERE id = @ProductId AND stock >= @Quantity
    """;

var affected = await connection.ExecuteAsync(new CommandDefinition(sql, new { request.ProductId, request.Quantity }, cancellationToken: ct));
if (affected == 0)
    return ProductErrors.InsufficientStock;
```

Um commit por caso de uso (`data-unit-of-work`). Contadores, saldos e estoque usam concorrência otimista (row version) ou update condicional. Efeito externo (HTTP, e-mail, SignalR) não faz parte da transação: acontece depois do commit (`data-notify-after-commit`).
