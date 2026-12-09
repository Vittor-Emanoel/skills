---
title: Operações atômicas, tudo ou nada e seguras sob concorrência
impact: HIGH
tags: atomicity, transactions, concurrency, dapper
---

## Operações atômicas

Cada operação de escrita deixa o sistema num estado válido: ou tudo é aplicado, ou nada. Ler, alterar em memória e gravar (read-modify-write) sem proteção perde atualização quando dois requests rodam ao mesmo tempo, e vários commits num caso de uso deixam dado pela metade se o segundo falhar.

**Errado:**

```csharp
var product = await unitOfWork.Products.GetByIdAsync(request.ProductId, ct);
product!.Stock -= request.Quantity;
await unitOfWork.Products.SaveAsync(product, ct);

using (var first = unitOfWork.BeginTransaction())
{
    await unitOfWork.WithTransaction(first).Orders.SaveAsync(order, ct);
    first.Commit();
}

using (var second = unitOfWork.BeginTransaction())
{
    await unitOfWork.WithTransaction(second).Payments.SaveAsync(payment, ct);
    second.Commit();
}
```

**Certo, com update condicional:**

```csharp
const string sql = """
    UPDATE products
    SET stock = stock - @Quantity
    WHERE client_id = @ClientId AND id = @ProductId AND stock >= @Quantity
    """;

var affected = await connection.ExecuteAsync(new CommandDefinition(
    sql, new { ClientId = clientId, request.ProductId, request.Quantity }, transaction, cancellationToken: ct));

if (affected == 0)
    return ProductErrors.InsufficientStock;
```

**Certo, com concorrência otimista por versão:**

```csharp
const string sql = """
    UPDATE orders
    SET status = @Status, version = version + 1
    WHERE client_id = @ClientId AND id = @Id AND version = @Version
    """;

var affected = await connection.ExecuteAsync(new CommandDefinition(
    sql, new { ClientId = clientId, order.Id, Status = order.Status.ToString(), order.Version }, transaction, cancellationToken: ct));

if (affected == 0)
    return OrderErrors.ChangedByAnotherUser;
```

**Certo, uma transação para o caso de uso:**

```csharp
using (var transaction = unitOfWork.BeginTransaction())
{
    var work = unitOfWork.WithTransaction(transaction);

    var reservation = await work.Products.ReserveStockAsync(request.ProductId, request.Quantity, ct);
    if (reservation.IsFailure)
        return reservation.Error;

    await work.Orders.SaveAsync(order, ct);
    await work.Payments.SaveAsync(payment, ct);

    transaction.Commit();
}
```

Um commit por caso de uso (`data-unit-of-work`). Contadores, saldos e estoque usam update condicional ou coluna de versão, sempre checando as linhas afetadas. Efeito externo (HTTP, e-mail, SignalR) não faz parte da transação: acontece depois do commit (`data-notify-after-commit`).
