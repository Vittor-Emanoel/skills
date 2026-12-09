---
title: O handler confirma uma vez pela Unit of Work; repository não salva
impact: HIGH
tags: unit-of-work, transactions, ef-core
---

## Unit of Work

O commit é decisão do caso de uso, não do repository. O handler faz todas as alterações e chama `unitOfWork.CommitAsync` uma vez no fim, então tudo é salvo junto ou nada é salvo. `SaveChangesAsync` dentro de repository cria commits parciais e transações escondidas.

**Errado:**

```csharp
public async Task AddAsync(Order order)
{
    db.Orders.Add(order);
    await db.SaveChangesAsync();
}

await orders.AddAsync(order);
await stock.DecreaseAsync(order.Items);
await payments.AddAsync(payment);
```

**Certo:**

```csharp
public interface IUnitOfWork
{
    Task CommitAsync(CancellationToken ct);
}

public sealed class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options), IUnitOfWork
{
    public DbSet<Order> Orders => Set<Order>();

    public Task CommitAsync(CancellationToken ct) => SaveChangesAsync(ct);
}
```

```csharp
orders.Add(order);
product.DecreaseStock(quantity);
payments.Add(payment);

await unitOfWork.CommitAsync(ct);
```

Um commit por command. Se o caso de uso precisar de transação explícita (vários `SaveChanges`, SQL bruto junto com EF), abra pela Unit of Work (`BeginTransactionAsync`) e respeite a execution strategy do provider. Domain events são publicados depois do commit com sucesso.
