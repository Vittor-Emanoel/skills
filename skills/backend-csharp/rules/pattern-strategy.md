---
title: Comportamento que varia por tipo vira strategy resolvida por DI
impact: MEDIUM-HIGH
tags: design-patterns, strategy, dependency-injection
---

## Strategy

Quando o mesmo passo muda conforme um tipo (forma de pagamento, transportadora, provedor de notificação) e cada variação tem lógica e dependências próprias, crie uma interface com uma implementação por variação. Um `switch` que cresce em cada handler com um `case` por tipo obriga a editar todos os handlers a cada tipo novo.

**Errado:**

```csharp
switch (request.Method)
{
    case PaymentMethod.CreditCard:
        var charge = await stripe.ChargeAsync(request.CardToken, amount);
        break;
    case PaymentMethod.Pix:
        var qr = await pixClient.CreateChargeAsync(amount, pixKey);
        break;
    case PaymentMethod.Boleto:
        var slip = await boletoApi.IssueAsync(customer.Document, amount);
        break;
}
```

**Certo:**

```csharp
public interface IPaymentStrategy
{
    PaymentMethod Method { get; }
    Task<Result<PaymentReceipt>> PayAsync(Payment payment, CancellationToken ct);
}

internal sealed class PixPaymentStrategy(IPixClient pix) : IPaymentStrategy
{
    public PaymentMethod Method => PaymentMethod.Pix;

    public async Task<Result<PaymentReceipt>> PayAsync(Payment payment, CancellationToken ct) { ... }
}
```

```csharp
services.AddScoped<IPaymentStrategy, CreditCardPaymentStrategy>();
services.AddScoped<IPaymentStrategy, PixPaymentStrategy>();
services.AddScoped<IPaymentStrategy, BoletoPaymentStrategy>();
```

O handler recebe a strategy pela factory (`pattern-factory`) ou por keyed services (`[FromKeyedServices(PaymentMethod.Pix)]`) quando a chave é fixa. Cada strategy tem seu teste unitário. Um `switch` pequeno que só mapeia valor (status para texto) continua sendo `switch`, não strategy.
