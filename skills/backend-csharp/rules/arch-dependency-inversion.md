---
title: Dependa de abstrações e consuma tudo do container
impact: CRITICAL
tags: dependency-inversion, dependency-injection, solid
---

## Inversão de dependência

Toda classe recebe suas dependências pelo construtor, tipadas pela interface, e o container de DI cria e entrega as instâncias. Handlers, controllers, jobs e services dependem de interfaces (`IOrderRepository`, `IDateTimeProvider`, `IEmailSender`, `IJobScheduler`), declaradas na camada interna e implementadas em `Infrastructure`.

`new` de service, classe estática com lógica ou I/O, `IServiceProvider.GetService` no meio do código (service locator), `DateTime.UtcNow` e `HttpClient` criados na mão impedem trocar a implementação e testar com Moq.

**Errado:**

```csharp
public sealed class CreateOrderCommandHandler
{
    private readonly OrderRepository orders = new(new SqlConnection(connectionString));

    public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
    {
        var now = DateTime.UtcNow;
        var price = await new HttpClient().GetFromJsonAsync<decimal>($"https://pricing/api/{request.ProductId}", ct);
        EmailHelper.Send(request.Email, "Order created");
    }
}
```

**Certo:**

```csharp
public sealed class CreateOrderCommandHandler(
    IOrderRepository orders,
    IPricingClient pricing,
    IDateTimeProvider clock,
    IJobScheduler jobs,
    IUnitOfWork unitOfWork)
    : IRequestHandler<CreateOrderCommand, Result<Guid>>
{
    public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
    {
        var price = await pricing.GetPriceAsync(request.ProductId, ct);
        ...
    }
}
```

```csharp
services.AddScoped<IOrderRepository, OrderRepository>();
services.AddSingleton<IDateTimeProvider, SystemDateTimeProvider>();
services.AddHttpClient<IPricingClient, PricingClient>(c => c.BaseAddress = new Uri(options.PricingUrl));
```

Respeite os lifetimes: singleton não depende de scoped (conexão, repository, Unit of Work). `HttpClient` sempre por `AddHttpClient`/typed client. Exceção: na Unit of Work com Dapper (`data-unit-of-work`), os repositories são criados pela própria Unit of Work porque dependem da conexão e da transação dela; quem consome recebe a Unit of Work do container. Entidades, value objects e DTOs são criados com `new` ou factory method; DI é para serviços, não para dados. Construtor com mais de cinco dependências é sinal de que a classe faz coisas demais (`arch-solid`).
