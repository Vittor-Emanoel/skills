---
title: Testes de integração e e2e com Testcontainers
impact: HIGH
tags: testing, integration, e2e, testcontainers, dapper
---

## Integração e e2e com Testcontainers

SQL escrito à mão, migrations e o fluxo HTTP de ponta a ponta só são provados contra infraestrutura de verdade. Testes de integração e e2e sobem as dependências com Testcontainers (o mesmo banco e versão de produção, Redis, etc.), rodam as migrations do projeto e usam `WebApplicationFactory` para o fluxo HTTP. Mockar `IDbConnection`, usar SQLite no lugar do banco real ou o provider InMemory do EF testa o mock, não o sistema.

**Errado:**

```csharp
var connection = new Mock<IDbConnection>();
var connection = new SqliteConnection("Data Source=:memory:");
var options = new DbContextOptionsBuilder<AppDbContext>().UseInMemoryDatabase("test").Options;
```

**Certo:**

```csharp
public sealed class ApiFactory : WebApplicationFactory<Program>, IAsyncLifetime
{
    private readonly MariaDbContainer _database = new MariaDbBuilder().WithImage("mariadb:11.4").Build();

    public string ConnectionString => _database.GetConnectionString();

    public async ValueTask InitializeAsync()
    {
        await _database.StartAsync();
        MigrationRunner.MigrateUp(ConnectionString);
    }

    protected override void ConfigureWebHost(IWebHostBuilder builder) =>
        builder.UseSetting("ConnectionStrings:Database", ConnectionString);

    public new async ValueTask DisposeAsync() => await _database.DisposeAsync();
}

public sealed class CreateOrderEndpointTests(ApiFactory factory) : IClassFixture<ApiFactory>
{
    [Fact]
    public async Task Post_WhenRequestIsValid_CreatesOrderAndReturns201()
    {
        var client = factory.CreateAuthenticatedClient(clientId: 42);

        using (var response = await client.PostAsJsonAsync("api/orders", OrderRequests.Valid()))
        {
            Assert.Equal(HttpStatusCode.Created, response.StatusCode);

            var id = await response.Content.ReadFromJsonAsync<Guid>();
            Assert.True(await factory.OrderExistsAsync(clientId: 42, id));
        }
    }
}
```

Integração cobre repositories e read services Dapper contra o banco real; e2e cobre o endpoint inteiro (autenticação, validação, handler, banco). Regra de negócio continua coberta por teste unitário (`test-handler-unit`). Cada teste prepara os próprios dados e não depende da ordem de execução (Respawn ou dados isolados por tenant). Crie os testes, mas não rode a suíte: informe quais testes foram criados e o comando para rodá-los.
