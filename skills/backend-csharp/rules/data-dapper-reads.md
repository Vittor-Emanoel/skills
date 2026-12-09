---
title: Leituras com Dapper, SQL parametrizado e projeção direta em DTO
impact: HIGH
tags: dapper, sql, queries, security
---

## Leituras com Dapper

Queries de leitura usam Dapper com SQL escrito à mão, selecionam só as colunas do DTO e passam todo valor como parâmetro. Interpolar valor no SQL abre SQL injection. `SELECT *` traz colunas que mudam com o schema.

**Errado:**

```csharp
var sql = $"SELECT * FROM orders WHERE customer_id = '{customerId}' ORDER BY {sortColumn}";
var orders = connection.Query<Order>(sql).ToList();
var page = orders.Skip(page * size).Take(size);
```

**Certo:**

```csharp
const string sql = """
    SELECT id, total, status, created_at AS CreatedAt
    FROM orders
    WHERE customer_id = @CustomerId
    ORDER BY created_at DESC
    LIMIT @Size OFFSET @Offset;

    SELECT COUNT(*) FROM orders WHERE customer_id = @CustomerId;
    """;

await using var connection = await connections.OpenAsync(ct);
await using var multi = await connection.QueryMultipleAsync(new CommandDefinition(
    sql,
    new { request.CustomerId, request.Size, Offset = (request.Page - 1) * request.Size },
    cancellationToken: ct));

var items = (await multi.ReadAsync<OrderSummary>()).ToList();
var total = await multi.ReadSingleAsync<int>();
```

Sempre use as versões `Async` com `CommandDefinition` para repassar o `CancellationToken`. Paginação e filtro acontecem no SQL, nunca em memória. Ordenação dinâmica usa uma lista fechada de colunas permitidas (`switch` para o nome da coluna), nunca o valor vindo do request. A conexão vem de `IDbConnectionFactory`, nunca de `new NpgsqlConnection` no handler.
