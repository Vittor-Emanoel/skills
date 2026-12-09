---
title: Application organizada por agregado e caso de uso
impact: CRITICAL
tags: architecture, folders, cqrs
---

## Pastas por caso de uso

Dentro de `Application`, agrupe por agregado e, dentro dele, uma pasta por caso de uso com o command/query, o handler, o validator e o DTO juntos. Pastas técnicas globais (`Commands/`, `Handlers/`, `Validators/`, `DTOs/`) espalham um caso de uso por quatro lugares.

**Errado:**

```
Application/
  Commands/CreateOrderCommand.cs
  Handlers/CreateOrderCommandHandler.cs
  Validators/CreateOrderCommandValidator.cs
  DTOs/OrderDto.cs
```

**Certo:**

```
Application/
  Abstractions/                 IUnitOfWork, IDateTimeProvider, behaviors
  Orders/
    CreateOrder/
      CreateOrderCommand.cs
      CreateOrderCommandHandler.cs
      CreateOrderCommandValidator.cs
    CancelOrder/
      CancelOrderCommand.cs
      CancelOrderCommandHandler.cs
    GetOrderById/
      GetOrderByIdQuery.cs
      GetOrderByIdQueryHandler.cs
      OrderResponse.cs
```

Os testes espelham a mesma árvore (`Application.Tests/Orders/CreateOrder/CreateOrderCommandHandlerTests.cs`). Um arquivo por tipo público, com o nome do tipo. Siga a organização existente se a solution já tiver outra convenção.
