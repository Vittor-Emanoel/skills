---
title: Escolha de implementação centralizada numa factory
impact: MEDIUM-HIGH
tags: design-patterns, factory, strategy, dependency-injection
---

## Factory

Quando a implementação depende de um valor em runtime (o método de pagamento do request, o tipo de relatório), uma factory escolhe a implementação num lugar só. Ela recebe as implementações registradas no DI; não usa `new` nem `IServiceProvider` como service locator dentro do handler.

**Errado:**

```csharp
public sealed class PayOrderCommandHandler(IServiceProvider provider)
{
    public async Task<Result> Handle(PayOrderCommand request, CancellationToken ct)
    {
        IPaymentStrategy strategy = request.Method == PaymentMethod.Pix
            ? provider.GetRequiredService<PixPaymentStrategy>()
            : new CreditCardPaymentStrategy(new StripeClient("sk_live_..."));
    }
}
```

**Certo:**

```csharp
public interface IPaymentStrategyFactory
{
    Result<IPaymentStrategy> For(PaymentMethod method);
}

internal sealed class PaymentStrategyFactory(IEnumerable<IPaymentStrategy> strategies) : IPaymentStrategyFactory
{
    private readonly Dictionary<PaymentMethod, IPaymentStrategy> _strategies =
        strategies.ToDictionary(s => s.Method);

    public Result<IPaymentStrategy> For(PaymentMethod method) =>
        _strategies.TryGetValue(method, out var strategy)
            ? Result<IPaymentStrategy>.Success(strategy)
            : PaymentErrors.UnsupportedMethod(method);
}
```

```csharp
var strategy = strategyFactory.For(request.Method);
if (strategy.IsFailure)
    return strategy.Error;

var receipt = await strategy.Value.PayAsync(payment, ct);
```

Método sem implementação registrada é erro do catálogo, não `KeyNotFoundException`. Um teste garante que todo valor do enum tem strategy registrada.
