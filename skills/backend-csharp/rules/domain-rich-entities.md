---
title: Entidade protege suas invariantes com construtor fechado e métodos de comportamento
impact: MEDIUM-HIGH
tags: domain, ddd, encapsulation
---

## Entidade rica

A entidade é a única que muda o próprio estado, por métodos com nome de ação do domínio (`Cancel`, `AddItem`, `Pay`) que checam a regra e devolvem `Result`. Setters públicos deixam qualquer handler pôr a entidade num estado inválido, e a regra se espalha por vários handlers.

**Errado:**

```csharp
public class Order
{
    public Guid Id { get; set; }
    public OrderStatus Status { get; set; }
    public List<OrderItem> Items { get; set; } = new();
}

if (order.Status == OrderStatus.Shipped)
    return OrderErrors.AlreadyShipped;
order.Status = OrderStatus.Canceled;
```

**Certo:**

```csharp
public sealed class Order : Entity
{
    private readonly List<OrderItem> _items = [];

    private Order() { }

    public Guid CustomerId { get; private set; }
    public OrderStatus Status { get; private set; }
    public DateTime? CanceledAt { get; private set; }
    public IReadOnlyList<OrderItem> Items => _items;
    public decimal Total => _items.Sum(i => i.Price * i.Quantity);

    public Result Cancel(DateTime now)
    {
        if (Status == OrderStatus.Shipped)
            return OrderErrors.AlreadyShipped;

        Status = OrderStatus.Canceled;
        CanceledAt = now;
        Raise(new OrderCanceledDomainEvent(Id));
        return Result.Success();
    }
}
```

Com Dapper, hidratação de estado privado usa um construtor privado ou factory de reconstituição na entidade (um construtor `private` sem parâmetros só é necessário se o projeto usa EF). Coleções são expostas como `IReadOnlyList<T>`. A entidade recebe a data como parâmetro em vez de chamar `DateTime.UtcNow`. Valores com regra própria (e-mail, dinheiro, documento) viram value objects (`sealed record`) validados na criação.
