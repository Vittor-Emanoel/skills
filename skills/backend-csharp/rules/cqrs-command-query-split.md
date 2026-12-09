---
title: Command escreve pelo domínio; query só lê e devolve DTO
impact: HIGH
tags: cqrs, mediatr, dapper, ef-core, repository
---

## Command e query separados

Command muda estado: carrega o agregado pelo repository, chama comportamento da entidade e confirma pela Unit of Work. Devolve `Result` ou `Result<Guid>`, nunca o agregado.

Query só lê e devolve um DTO de resposta, nunca a entidade. A leitura pode vir de dois lugares, conforme o que o projeto já tem:

- **Método de leitura no repository** quando ele já existe ou quando a consulta é usada também por commands: projeção com `AsNoTracking` + `Select` direto no DTO.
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
    void Add(Order order);
}

internal sealed class OrderRepository(AppDbContext db) : IOrderRepository
{
    public Task<OrderResponse?> GetResponseByIdAsync(Guid id, CancellationToken ct) =>
        db.Orders
            .AsNoTracking()
            .Where(o => o.Id == id)
            .Select(o => new OrderResponse(o.Id, o.CustomerId, o.Total, o.Status.ToString()))
            .SingleOrDefaultAsync(ct);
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

O handler depende de uma interface (`IOrderRepository`, `IOrderReadService`) e a implementação com EF ou Dapper fica em `Infrastructure` (`arch-dependency-inversion`). Query nunca escreve, nem `LastViewedAt`. Detalhes de SQL em `data-dapper-reads`.
