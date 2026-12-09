---
title: Validação de entrada em validator + pipeline behavior
impact: HIGH
tags: cqrs, mediatr, validation, fluentvalidation
---

## Validação no pipeline

Formato de entrada (campo obrigatório, tamanho, faixa, lista não vazia) é validado num `AbstractValidator<TCommand>` e executado por um `IPipelineBehavior` antes do handler, que devolve `Result` com erro de validação. O handler recebe um command já válido e só cuida de regra de negócio, que depende de estado (`domain-rich-entities`).

**Errado:**

```csharp
public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
{
    if (request.CustomerId == Guid.Empty)
        return Error.Validation("Order.CustomerRequired", "Customer is required");
    if (request.Items is null || request.Items.Count == 0)
        return Error.Validation("Order.ItemsRequired", "Order must have items");
}
```

**Certo:**

```csharp
public sealed class CreateOrderCommandValidator : AbstractValidator<CreateOrderCommand>
{
    public CreateOrderCommandValidator()
    {
        RuleFor(c => c.CustomerId).NotEmpty();
        RuleFor(c => c.Items).NotEmpty();
        RuleForEach(c => c.Items).ChildRules(item =>
        {
            item.RuleFor(i => i.ProductId).NotEmpty();
            item.RuleFor(i => i.Quantity).GreaterThan(0);
        });
    }
}
```

```csharp
public sealed class ValidationBehavior<TRequest, TResponse>(IEnumerable<IValidator<TRequest>> validators)
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : notnull
    where TResponse : IResultBase
{
    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        var failures = (await Task.WhenAll(validators.Select(v => v.ValidateAsync(request, ct))))
            .SelectMany(r => r.Errors)
            .ToList();

        if (failures.Count == 0)
            return await next();

        return ResultFactory.ValidationFailure<TResponse>(failures);
    }
}
```

Validator não acessa banco. Checagem que depende de dado (e-mail já cadastrado, estoque) é regra de negócio e fica no handler ou na entidade.
