---
title: Criação com regra passa por Create que devolve Result
impact: MEDIUM-HIGH
tags: domain, factory-method, invariants
---

## Factory method na entidade

Uma entidade nasce válida. Quando a criação tem regra, o construtor é `private` e a entidade expõe `static Result<T> Create(...)`, que valida e devolve o erro do catálogo. Com `new Order { ... }` e object initializer, qualquer código cria pedido sem item ou com total negativo.

**Errado:**

```csharp
var order = new Order
{
    Id = Guid.NewGuid(),
    CustomerId = request.CustomerId,
    Status = OrderStatus.Pending,
};
foreach (var item in request.Items)
    order.Items.Add(new OrderItem { ProductId = item.ProductId, Quantity = item.Quantity });
```

**Certo:**

```csharp
public static Result<Order> Create(Guid customerId, IReadOnlyList<OrderLine> lines, DateTime now)
{
    if (lines.Count == 0)
        return OrderErrors.Empty;

    var order = new Order
    {
        Id = Guid.CreateVersion7(),
        CustomerId = customerId,
        Status = OrderStatus.Pending,
        CreatedAt = now,
    };

    order._items.AddRange(lines.Select(l => new OrderItem(order.Id, l.ProductId, l.Price, l.Quantity)));
    order.Raise(new OrderCreatedDomainEvent(order.Id));
    return order;
}
```

```csharp
var order = Order.Create(request.CustomerId, lines, clock.UtcNow);
if (order.IsFailure)
    return order.Error;

orders.Add(order.Value);
```

Criação sem regra pode usar construtor público com os campos obrigatórios. Escolher *qual* tipo criar a partir de um parâmetro é outro problema: veja `pattern-factory`.
