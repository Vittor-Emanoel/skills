---
title: Queries Dapper e repositories testados contra banco real
impact: HIGH
tags: testing, integration, testcontainers, dapper
---

## Integração com banco real

SQL escrito à mão e mapeamento do EF só são provados contra o banco de verdade. Mockar `IDbConnection` ou usar o provider InMemory do EF testa o mock, não o SQL. Use Testcontainers com o mesmo banco de produção e `WebApplicationFactory` para testes de endpoint.

**Errado:**

```csharp
var options = new DbContextOptionsBuilder<AppDbContext>().UseInMemoryDatabase("test").Options;
var connection = new Mock<IDbConnection>();
```

**Certo:**

```csharp
public sealed class DatabaseFixture : IAsyncLifetime
{
    private readonly PostgreSqlContainer _container = new PostgreSqlBuilder().WithImage("postgres:17").Build();

    public string ConnectionString => _container.GetConnectionString();

    public async ValueTask InitializeAsync()
    {
        await _container.StartAsync();
        await using (var db = new AppDbContext(new DbContextOptionsBuilder<AppDbContext>().UseNpgsql(ConnectionString).Options))
        {
            await db.Database.MigrateAsync();
        }
    }

    public ValueTask DisposeAsync() => _container.DisposeAsync();
}

public sealed class GetCustomerOrdersQueryHandlerTests(DatabaseFixture database) : IClassFixture<DatabaseFixture>
{
    [Fact]
    public async Task Handle_WhenCustomerHasOrders_ReturnsNewestFirst()
    {
        var customerId = await database.SeedCustomerWithOrdersAsync(count: 3);
        var handler = new GetCustomerOrdersQueryHandler(new NpgsqlConnectionFactory(database.ConnectionString));

        var result = await handler.Handle(new GetCustomerOrdersQuery(customerId, Page: 1, Size: 10), CancellationToken.None);

        Assert.Equal(3, result.Value.Items.Count);
        Assert.True(result.Value.Items.SequenceEqual(result.Value.Items.OrderByDescending(o => o.CreatedAt)));
    }
}
```

Integração cobre queries Dapper, repositories, configurações EF e o fluxo HTTP de ponta a ponta. Regra de negócio continua coberta por teste unitário. Cada teste prepara e limpa os próprios dados (Respawn ou transação revertida).
