---
title: Cada camada registra seus serviços num AddX próprio
impact: CRITICAL
tags: architecture, dependency-injection
---

## Registro por camada

Cada camada expõe um método de extensão (`AddApplication`, `AddInfrastructure`) que registra o que ela implementa. `Program.cs` só chama esses métodos e monta o pipeline HTTP. Registro espalhado no `Program.cs` acopla a Api a detalhes de infraestrutura.

**Errado:**

```csharp
builder.Services.AddDbContext<AppDbContext>(o => o.UseNpgsql(cs));
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<ICustomerRepository, CustomerRepository>();
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();
builder.Services.AddMediatR(c => c.RegisterServicesFromAssembly(typeof(CreateOrderCommand).Assembly));
builder.Services.AddHangfire(...);
```

**Certo:**

```csharp
builder.Services
    .AddApplication()
    .AddInfrastructure(builder.Configuration);
```

```csharp
namespace Company.Product.Infrastructure;

public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructure(this IServiceCollection services, IConfiguration configuration)
    {
        var connectionString = configuration.GetConnectionString("Database")
            ?? throw new InvalidOperationException("Connection string 'Database' is missing");

        services.AddDbContext<AppDbContext>(o => o.UseNpgsql(connectionString));
        services.AddScoped<IUnitOfWork>(sp => sp.GetRequiredService<AppDbContext>());
        services.AddScoped<IOrderRepository, OrderRepository>();
        services.AddSingleton<IDbConnectionFactory>(new NpgsqlConnectionFactory(connectionString));

        return services;
    }
}
```

Configuração tipada com `IOptions<T>` + `ValidateOnStart()`; nada de `configuration["Key"]` espalhado pelo código. Segredos ficam em user secrets ou variáveis de ambiente, nunca no `appsettings.json` versionado.
