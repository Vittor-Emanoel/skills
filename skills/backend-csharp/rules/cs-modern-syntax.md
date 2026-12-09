---
title: File-scoped namespace, primary constructor, collection expressions
impact: MEDIUM
tags: csharp, syntax, modern
---

## C# moderno

Use os recursos da versão de C# do projeto que cortam ruído: file-scoped namespace, primary constructor para injeção de dependência, collection expressions, `var` quando o tipo é óbvio, pattern matching e raw string literals para SQL.

**Errado:**

```csharp
namespace Company.Product.Application.Orders
{
    public class CancelOrderCommandHandler : IRequestHandler<CancelOrderCommand, Result>
    {
        private readonly IOrderRepository _orderRepository;
        private readonly IUnitOfWork _unitOfWork;

        public CancelOrderCommandHandler(IOrderRepository orderRepository, IUnitOfWork unitOfWork)
        {
            _orderRepository = orderRepository;
            _unitOfWork = unitOfWork;
        }

        private readonly List<string> _allowed = new List<string>() { "pending", "paid" };
    }
}
```

**Certo:**

```csharp
namespace Company.Product.Application.Orders.CancelOrder;

public sealed class CancelOrderCommandHandler(IOrderRepository orders, IUnitOfWork unitOfWork)
    : IRequestHandler<CancelOrderCommand, Result>
{
    private static readonly string[] Allowed = ["pending", "paid"];
}
```

Prefira `is null`, `is not`, `switch` expression e `is { Status: OrderStatus.Pending }` a cadeias de `if`/`==`. `using` globais comuns ficam em `GlobalUsings.cs` ou no `.csproj`. A formatação segue o `.editorconfig` do repositório; rode `dotnet format` antes de terminar.
