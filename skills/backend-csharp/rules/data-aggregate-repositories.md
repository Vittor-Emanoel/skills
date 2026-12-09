---
title: Um repository por agregado, com métodos de intenção
impact: HIGH
tags: repository, ef-core, ddd
---

## Repository por agregado

O repository existe para carregar e adicionar agregados no lado da escrita. Tem só os métodos que os commands usam, com nome de intenção, e devolve a entidade completa. Repository genérico (`IRepository<T>`) com `GetAll`, `Find(Expression<...>)` ou que expõe `IQueryable` vaza o EF para a `Application` e vira um DbContext disfarçado.

**Errado:**

```csharp
public interface IRepository<T> where T : class
{
    IQueryable<T> Query();
    Task<List<T>> GetAllAsync();
    Task<T?> FindAsync(Expression<Func<T, bool>> predicate);
    Task UpdateAsync(T entity);
    Task SaveAsync();
}
```

**Certo:**

```csharp
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(Guid id, CancellationToken ct);
    Task<bool> HasOpenOrderAsync(Guid customerId, CancellationToken ct);
    void Add(Order order);
    void Remove(Order order);
}

internal sealed class OrderRepository(AppDbContext db) : IOrderRepository
{
    public Task<Order?> GetByIdAsync(Guid id, CancellationToken ct) =>
        db.Orders.Include(o => o.Items).SingleOrDefaultAsync(o => o.Id == id, ct);

    public Task<bool> HasOpenOrderAsync(Guid customerId, CancellationToken ct) =>
        db.Orders.AnyAsync(o => o.CustomerId == customerId && o.Status == OrderStatus.Pending, ct);

    public void Add(Order order) => db.Orders.Add(order);

    public void Remove(Order order) => db.Orders.Remove(order);
}
```

Não existe `Update`: a entidade carregada já é rastreada, e as mudanças vão no commit. O repository pode ter métodos de leitura que projetam direto em DTO com `AsNoTracking` quando a consulta é próxima do agregado; listagens e relatórios pesados vão para um read service com Dapper (`cqrs-command-query-split`). Para performance de EF Core (N+1, `Include` demais, split query), use o skill `optimizing-ef-core-queries`.
