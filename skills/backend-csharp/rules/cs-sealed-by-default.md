---
title: Classes sealed e membros private por padrão
impact: MEDIUM
tags: csharp, encapsulation, visibility
---

## Fechado por padrão

Classes nascem `sealed` e membros nascem `private`; abra só quando houver motivo. Implementações em `Infrastructure` são `internal sealed`, porque fora da camada só a interface importa. Isso deixa claro o que é contrato público e permite otimizações do JIT.

**Errado:**

```csharp
public class OrderRepository : IOrderRepository { }
public class CreateOrderCommandHandler : IRequestHandler<CreateOrderCommand, Result<Guid>>
{
    public IOrderRepository Orders { get; set; }
}
```

**Certo:**

```csharp
internal sealed class OrderRepository(int clientId, IDbConnection connection, IDbTransaction? transaction) : IOrderRepository { }

public sealed class CreateOrderCommandHandler(IOrderRepository orders, IUnitOfWork unitOfWork)
    : IRequestHandler<CreateOrderCommand, Result<Guid>> { }
```

Tipos `internal` testados em outro projeto usam `InternalsVisibleTo` no `.csproj`. Classe base abstrata (`Entity`, `ValueObject`) é a exceção natural.
