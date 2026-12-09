---
title: Erros nomeados por agregado
impact: HIGH
tags: result-pattern, errors, domain
---

## Catálogo de erros

Cada agregado tem uma classe estática com seus erros (`OrderErrors`), cada um com código estável no formato `Aggregate.Reason`. Strings de erro criadas no meio do handler se repetem com textos diferentes e não podem ser comparadas em teste nem pelo cliente.

**Errado:**

```csharp
return Error.NotFound("not_found", $"Order {id} not found!!");
return Error.Conflict("ERR_001", "Cannot cancel");
```

**Certo:**

```csharp
namespace Company.Product.Domain.Orders;

public static class OrderErrors
{
    public static readonly Error NotFound =
        Error.NotFound("Order.NotFound", "Order was not found");

    public static readonly Error AlreadyShipped =
        Error.Conflict("Order.AlreadyShipped", "Shipped orders cannot be canceled");

    public static Error InsufficientStock(Guid productId) =>
        Error.Conflict("Order.InsufficientStock", $"Product {productId} does not have enough stock");
}
```

O código é o contrato com o front e com os testes (`Assert.Equal(OrderErrors.NotFound, result.Error)`), então não mude código existente. A descrição é em inglês e não inclui dado sensível.
