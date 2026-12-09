---
title: using sempre com bloco e chaves
impact: MEDIUM
tags: csharp, idisposable, using, resources
---

## using com bloco

Recursos descartáveis (conexão, transação, stream, scope, `HttpResponseMessage`) são abertos com `using (...) { }` ou `await using (...) { }`, com chaves que delimitam exatamente onde o recurso vive. A declaração `using var` sem bloco só descarta no fim do método e esconde por quanto tempo a conexão ou a transação ficam abertas.

**Errado:**

```csharp
using var connection = await connections.OpenAsync(ct);
await using var transaction = await connection.BeginTransactionAsync(ct);
var orders = await connection.QueryAsync<OrderSummary>(sql, transaction: transaction);
await transaction.CommitAsync(ct);
return orders.ToList();
```

**Certo:**

```csharp
using (var connection = await connections.OpenAsync(ct))
{
    await using (var transaction = await connection.BeginTransactionAsync(ct))
    {
        var orders = await connection.QueryAsync<OrderSummary>(
            new CommandDefinition(sql, transaction: transaction, cancellationToken: ct));

        await transaction.CommitAsync(ct);
        return orders.ToList();
    }
}
```

Dois recursos com o mesmo escopo podem ser empilhados (`using (var a = ...) using (var b = ...) { }`). Mantenha o bloco o menor possível: trabalho que não usa o recurso fica fora dele. Use `await using (...)` para tipos `IAsyncDisposable`.
