---
title: Commands, queries e DTOs como sealed record
impact: HIGH
tags: cqrs, records, immutability
---

## Mensagens imutáveis

Commands, queries, requests da API e DTOs de resposta são `sealed record` com construtor posicional. São imutáveis, têm igualdade por valor e cabem numa linha. Classe com `{ get; set; }` permite que o handler altere a entrada e aceita objeto meio preenchido.

**Errado:**

```csharp
public class CreateOrderCommand : IRequest<Result<Guid>>
{
    public Guid CustomerId { get; set; }
    public List<OrderItemDto> Items { get; set; } = new();
}
```

**Certo:**

```csharp
public sealed record CreateOrderCommand(Guid CustomerId, IReadOnlyList<OrderItemInput> Items)
    : IRequest<Result<Guid>>;

public sealed record OrderItemInput(Guid ProductId, int Quantity);

public sealed record OrderResponse(Guid Id, Guid CustomerId, decimal Total, string Status);
```

Sempre que possível, commands, queries e DTOs de request/response são records; só use classe quando um framework exigir (ex.: binding que precisa de setter). Coleções em mensagens são `IReadOnlyList<T>`. O request da API e o command podem ser o mesmo tipo quando têm o mesmo formato; separe quando o command precisa de dado que não vem do body (id da rota, usuário autenticado).
