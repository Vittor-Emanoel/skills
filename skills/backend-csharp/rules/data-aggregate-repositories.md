---
title: Um repository por agregado, com métodos de intenção
impact: HIGH
tags: repository, dapper, ddd
---

## Repository por agregado

Cada agregado tem um repository com só os métodos que os casos de uso usam, com nome de intenção (`GetByIdAsync`, `SaveAsync`, `HasOpenOrderAsync`). Todo comando SQL recebe a transação atual e filtra pelo tenant quando o sistema é multi-tenant. Repository genérico (`IRepository<T>`) com `GetAll`, `Find(predicate)` ou que expõe `IDbConnection` para fora vira um acesso a banco disfarçado e espalha SQL pela `Application`.

**Errado:**

```csharp
public interface IRepository<T> where T : class
{
    IDbConnection Connection { get; }
    Task<IEnumerable<T>> GetAllAsync();
    Task<T?> FindAsync(string where, object parameters);
    Task SaveAsync(T entity);
}

public async Task SaveAsync(Order order)
{
    using (var transaction = connection.BeginTransaction())
    {
        await connection.ExecuteAsync("UPDATE orders SET status = '" + order.Status + "' WHERE id = " + order.Id, transaction: transaction);
        transaction.Commit();
    }
}
```

**Certo:**

```csharp
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(Guid id, CancellationToken ct);
    Task<OrderResponse?> GetResponseByIdAsync(Guid id, CancellationToken ct);
    Task<bool> HasOpenOrderAsync(Guid customerId, CancellationToken ct);
    Task SaveAsync(Order order, CancellationToken ct);
}

internal sealed class OrderRepository(int clientId, IDbConnection connection, IDbTransaction? transaction) : IOrderRepository
{
    public Task<Order?> GetByIdAsync(Guid id, CancellationToken ct)
    {
        const string sql = """
            SELECT id, customer_id AS CustomerId, status, total, created_at AS CreatedAt
            FROM orders
            WHERE client_id = @ClientId AND id = @Id
            """;

        return connection.QuerySingleOrDefaultAsync<Order>(
            new CommandDefinition(sql, new { ClientId = clientId, Id = id }, transaction, cancellationToken: ct));
    }

    public Task SaveAsync(Order order, CancellationToken ct)
    {
        const string sql = """
            INSERT INTO orders (id, client_id, customer_id, status, total, created_at)
            VALUES (@Id, @ClientId, @CustomerId, @Status, @Total, @CreatedAt)
            ON DUPLICATE KEY UPDATE status = @Status, total = @Total
            """;

        return connection.ExecuteAsync(new CommandDefinition(
            sql,
            new { order.Id, ClientId = clientId, order.CustomerId, Status = order.Status.ToString(), order.Total, order.CreatedAt },
            transaction,
            cancellationToken: ct));
    }
}
```

O repository não abre nem confirma transação: usa a que recebeu da Unit of Work (`data-unit-of-work`). SQL sempre parametrizado (`data-dapper-reads`). Métodos de leitura que projetam direto em DTO podem ficar no repository quando a consulta é próxima do agregado; listagens e relatórios pesados vão para um read service. A sintaxe de upsert segue o banco do projeto (`ON DUPLICATE KEY` no MySQL/MariaDB, `ON CONFLICT` no Postgres). Com EF Core, veja `data-ef-configurations`.
