---
title: Command escreve pelo domínio; query só lê e devolve DTO
impact: HIGH
tags: cqrs, mediatr, dapper, ef-core, repository
---

## Command e query separados

Command muda estado: carrega o agregado pelo repository, chama comportamento da entidade e confirma pela Unit of Work. Devolve `Result` ou `Result<Guid>`, nunca o agregado.

Query só lê e devolve um DTO de resposta, nunca a entidade. A leitura pode vir de dois lugares, conforme o que o projeto já tem:

- **Método de leitura no repository** quando ele já existe ou quando a consulta é usada também por commands: consulta Dapper que projeta direto no DTO.
- **Dapper** para telas, listagens, relatórios e consultas com join/agregação que não têm a ver com o modelo de escrita.

Antes de criar uma query nova, procure um método no repository que já responda. Não duplique a mesma consulta nos dois lugares.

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

**Certo, com método do repository:**

```csharp
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(Guid id, CancellationToken ct);
    Task<OrderResponse?> GetResponseByIdAsync(Guid id, CancellationToken ct);
    Task SaveAsync(Order order, CancellationToken ct);
}

internal sealed class OrderRepository(int clientId, IDbConnection connection, IDbTransaction? transaction) : IOrderRepository
{
    public Task<OrderResponse?> GetResponseByIdAsync(Guid id, CancellationToken ct)
    {
        const string sql = """
            SELECT id, customer_id AS CustomerId, total, status
            FROM orders
            WHERE client_id = @ClientId AND id = @Id
            """;

        return connection.QuerySingleOrDefaultAsync<OrderResponse>(
            new CommandDefinition(sql, new { ClientId = clientId, Id = id }, transaction, cancellationToken: ct));
    }
}

public sealed class GetOrderByIdQueryHandler(IOrderRepository orders)
    : IRequestHandler<GetOrderByIdQuery, Result<OrderResponse>>
{
    public async Task<Result<OrderResponse>> Handle(GetOrderByIdQuery request, CancellationToken ct)
    {
        var order = await orders.GetResponseByIdAsync(request.Id, ct);
        return order is null ? OrderErrors.NotFound : order;
    }
}
```

**Certo, com Dapper:**

```csharp
public sealed class GetCustomerOrdersQueryHandler(IOrderReadService reads)
    : IRequestHandler<GetCustomerOrdersQuery, Result<PagedResponse<OrderSummary>>>
{
    public async Task<Result<PagedResponse<OrderSummary>>> Handle(GetCustomerOrdersQuery request, CancellationToken ct) =>
        await reads.GetByCustomerAsync(request.CustomerId, request.Page, request.Size, ct);
}
```

O handler depende de uma interface (`IOrderRepository`, `IOrderReadService`) e a implementação fica em `Infrastructure` (`arch-dependency-inversion`). Query nunca escreve, nem `LastViewedAt`. Detalhes de SQL em `data-dapper-reads`.
