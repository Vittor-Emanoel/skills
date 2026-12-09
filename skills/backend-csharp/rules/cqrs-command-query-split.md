---
title: Command escreve pelo domínio; query lê com Dapper e devolve DTO
impact: HIGH
tags: cqrs, mediatr, dapper, ef-core
---

## Command e query separados

Command muda estado: carrega o agregado pelo repository, chama comportamento da entidade e confirma pela Unit of Work. Devolve `Result` ou `Result<Guid>`, nunca o agregado. Query só lê: SQL com Dapper projetando direto no DTO de resposta, sem passar por entidade, repository ou change tracker.

**Errado:**

```csharp
public sealed class GetOrderByIdQueryHandler(IOrderRepository orders)
    : IRequestHandler<GetOrderByIdQuery, Result<Order>>
{
    public async Task<Result<Order>> Handle(GetOrderByIdQuery request, CancellationToken ct)
    {
        var order = await orders.GetByIdAsync(request.Id, ct);
        order!.LastViewedAt = DateTime.UtcNow;
        return order;
    }
}
```

**Certo:**

```csharp
public sealed record GetOrderByIdQuery(Guid Id) : IRequest<Result<OrderResponse>>;

public sealed class GetOrderByIdQueryHandler(IDbConnectionFactory connections)
    : IRequestHandler<GetOrderByIdQuery, Result<OrderResponse>>
{
    public async Task<Result<OrderResponse>> Handle(GetOrderByIdQuery request, CancellationToken ct)
    {
        const string sql = """
            SELECT id, customer_id AS CustomerId, total, status
            FROM orders
            WHERE id = @Id
            """;

        await using var connection = await connections.OpenAsync(ct);
        var order = await connection.QuerySingleOrDefaultAsync<OrderResponse>(
            new CommandDefinition(sql, new { request.Id }, cancellationToken: ct));

        return order is null ? OrderErrors.NotFound : order;
    }
}
```

Query nunca escreve. Se o handler de query fica na `Application`, ele depende de `IDbConnectionFactory` (abstração) e o SQL pode ficar nele; se o projeto preferir, mova o SQL para um query service em `Infrastructure`. Detalhes de SQL em `data-dapper-reads`.
