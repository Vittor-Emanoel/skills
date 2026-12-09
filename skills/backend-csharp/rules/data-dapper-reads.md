---
title: Leituras com Dapper, SQL parametrizado e projeção direta em DTO
impact: HIGH
tags: dapper, sql, queries, security
---

## Leituras com Dapper

Leituras com Dapper ficam num read service em `Infrastructure` (implementando uma interface da `Application`), com SQL escrito à mão, selecionando só as colunas do DTO e passando todo valor como parâmetro. Interpolar valor no SQL abre SQL injection, e `SELECT *` traz colunas que mudam com o schema.

**Errado:**

```csharp
var sql = $"SELECT * FROM orders WHERE customer_id = '{customerId}' ORDER BY {sortColumn}";
var orders = connection.Query<Order>(sql).ToList();
var page = orders.Skip(page * size).Take(size);
```

**Certo:**

```csharp
internal sealed class OrderReadService(IDbConnectionFactory connections) : IOrderReadService
{
    public async Task<PagedResponse<OrderSummary>> GetByCustomerAsync(Guid customerId, int page, int size, CancellationToken ct)
    {
        const string sql = """
            SELECT id, total, status, created_at AS CreatedAt
            FROM orders
            WHERE customer_id = @CustomerId
            ORDER BY created_at DESC
            LIMIT @Size OFFSET @Offset;

            SELECT COUNT(*) FROM orders WHERE customer_id = @CustomerId;
            """;

        var parameters = new { CustomerId = customerId, Size = size, Offset = (page - 1) * size };

        using (var connection = await connections.OpenAsync(ct))
        using (var multi = await connection.QueryMultipleAsync(new CommandDefinition(sql, parameters, cancellationToken: ct)))
        {
            var items = (await multi.ReadAsync<OrderSummary>()).ToList();
            var total = await multi.ReadSingleAsync<int>();
            return new PagedResponse<OrderSummary>(items, total, page, size);
        }
    }
}
```

Sempre use as versões `Async` com `CommandDefinition` para repassar o `CancellationToken`. Paginação e filtro acontecem no SQL, nunca em memória. Ordenação dinâmica usa uma lista fechada de colunas permitidas (`switch` para o nome da coluna), nunca o valor vindo do request. A conexão vem de `IDbConnectionFactory` injetada, nunca de `new NpgsqlConnection` no código.
