---
title: Unit of Work controla a transação; um commit por caso de uso
impact: HIGH
tags: unit-of-work, transactions, ef-core, dapper
---

## Unit of Work

O commit é decisão do caso de uso, não do repository. Todas as alterações de um caso de uso são confirmadas juntas, uma vez, no fim: ou tudo é salvo, ou nada. Repository que salva sozinho cria commits parciais e transações escondidas.

Existem duas variantes. Identifique qual o projeto usa antes de escrever e siga essa variante.

### Variante A: EF Core

O `DbContext` é a Unit of Work. Repositories são injetados separadamente e só adicionam ou carregam entidades; o handler chama `CommitAsync` no fim.

**Errado:**

```csharp
public async Task AddAsync(Order order)
{
    db.Orders.Add(order);
    await db.SaveChangesAsync();
}
```

**Certo:**

```csharp
public sealed class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options), IUnitOfWork
{
    public DbSet<Order> Orders => Set<Order>();

    public Task CommitAsync(CancellationToken ct) => SaveChangesAsync(ct);
}
```

```csharp
orders.Add(order);
payments.Add(payment);

await unitOfWork.CommitAsync(ct);
```

### Variante B: Dapper com repositories expostos pela Unit of Work

A Unit of Work é dona da conexão e da transação e expõe os repositories como propriedades. Cada repository recebe a conexão, a transação atual e o tenant. `BeginTransaction()` abre a transação e `WithTransaction(transaction)` devolve uma Unit of Work em que todos os repositories compartilham essa transação.

```csharp
public interface IUnitOfWork
{
    IOrderRepository Orders { get; }
    IPaymentRepository Payments { get; }
    IDbTransaction BeginTransaction();
    IUnitOfWork WithTransaction(IDbTransaction transaction);
}

internal sealed class UnitOfWork : IUnitOfWork
{
    private readonly Dictionary<Type, object> _repositories = [];
    private readonly ITenantContext _tenant;
    private readonly IDbConnection _connection;
    private readonly IDbTransaction? _transaction;

    public UnitOfWork(ITenantContext tenant, IDbConnection connection, IDbTransaction? transaction = null)
    {
        _tenant = tenant;
        _connection = connection;
        _transaction = transaction;
    }

    public IOrderRepository Orders => Get(() => new OrderRepository(_tenant.Id, _connection, _transaction));
    public IPaymentRepository Payments => Get(() => new PaymentRepository(_tenant.Id, _connection, _transaction));

    public IDbTransaction BeginTransaction()
    {
        if (_connection.State == ConnectionState.Closed)
            _connection.Open();

        return _connection.BeginTransaction();
    }

    public IUnitOfWork WithTransaction(IDbTransaction transaction) => new UnitOfWork(_tenant, _connection, transaction);

    private T Get<T>(Func<T> create) where T : class
    {
        if (_repositories.TryGetValue(typeof(T), out var repository))
            return (T)repository;

        var created = create();
        _repositories[typeof(T)] = created;
        return created;
    }
}
```

**Errado:**

```csharp
using (var transaction = unitOfWork.BeginTransaction())
{
    var work = unitOfWork.WithTransaction(transaction);
    await work.Orders.SaveAsync(order, ct);
    await unitOfWork.Payments.SaveAsync(payment, ct);
    transaction.Commit();
    await hub.Clients.User(userId).SendAsync("OrderPaid", order.Id, ct);
}
```

O pagamento foi gravado pela Unit of Work sem transação (`unitOfWork.Payments`), então fica salvo mesmo se o commit falhar, e a notificação saiu de dentro do bloco da transação.

**Certo:**

```csharp
using (var transaction = unitOfWork.BeginTransaction())
{
    var work = unitOfWork.WithTransaction(transaction);

    await work.Orders.SaveAsync(order, ct);
    await work.Payments.SaveAsync(payment, ct);

    transaction.Commit();
}

await notifier.OrderPaidAsync(order.CustomerId, order.Id, ct);
```

Regras da variante B:

- Dentro do bloco da transação, todo acesso a dados passa pela instância retornada por `WithTransaction`, nunca pela Unit of Work original.
- `Commit()` é a última linha do bloco. Sair do bloco sem commit (exceção ou `return` de erro) faz rollback no `Dispose`.
- A Unit of Work vem do container; os repositories são criados por ela porque dependem da conexão e da transação dela. Quem consome não faz `new` de repository.
- Repository novo entra como uma propriedade da Unit of Work, criada na primeira chamada e reaproveitada, seguindo o padrão já existente.
- Leituras pesadas (relatórios) podem usar uma Unit of Work de leitura separada, apontando para a réplica, e nunca abrem transação de escrita.
- Em sistema multi-tenant, veja `data-tenant-context`.

Nas duas variantes: um commit por caso de uso, efeito externo (SignalR, e-mail, HTTP) só depois do commit (`data-notify-after-commit`), e domain events publicados depois do commit com sucesso.
