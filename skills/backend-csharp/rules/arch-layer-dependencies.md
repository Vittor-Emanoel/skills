---
title: Dependências apontam para dentro
impact: CRITICAL
tags: architecture, clean-architecture, layers
---

## Dependências para dentro

Cada camada só referencia as camadas internas. `Domain` não referencia nada da solution nem pacotes de infraestrutura. `Application` referencia `Domain` e declara as interfaces de que precisa (repositories, Unit of Work, query services, clock, email). `Infrastructure` implementa essas interfaces com EF Core, Dapper, Hangfire e clientes HTTP. `Api` junta tudo e expõe HTTP.

```
src/
  Company.Product.Domain/          entidades, value objects, erros de domínio, interfaces de repository
  Company.Product.Application/     commands, queries, handlers, validators, interfaces de serviços externos
  Company.Product.Infrastructure/  DbContext, configurações EF, repositories, queries Dapper, jobs, integrações
  Company.Product.Api/             controllers, mapeamento de Result para HTTP, Program.cs
tests/
  Company.Product.Domain.Tests/
  Company.Product.Application.Tests/
  Company.Product.Infrastructure.Tests/
  Company.Product.Api.Tests/
```

**Errado:**

```csharp
namespace Company.Product.Domain.Orders;

using Microsoft.EntityFrameworkCore;

[Table("orders")]
public sealed class Order { }

namespace Company.Product.Application.Orders;

public sealed class CreateOrderCommandHandler(AppDbContext db) { }
```

**Certo:**

```csharp
namespace Company.Product.Application.Abstractions;

public interface IUnitOfWork
{
    Task CommitAsync(CancellationToken ct);
}

namespace Company.Product.Application.Orders.CreateOrder;

public sealed class CreateOrderCommandHandler(IOrderRepository orders, IUnitOfWork unitOfWork) { }
```

Interface de repository fica em `Domain` (ou em `Application`, se o projeto já usa assim); a implementação fica sempre em `Infrastructure`. DTO de resposta da API não entra em `Domain`. Se o projeto tiver testes de arquitetura (NetArchTest, ArchUnitNET), mantenha-os passando.
