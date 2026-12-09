---
title: Validação pura com DataAnnotations no DTO do request
impact: CRITICAL
tags: validation, data-annotations, api, dto
---

## Validação no DTO do request

Validação pura, que só olha o próprio valor (obrigatório, tamanho, faixa, formato de e-mail, regex), fica em DataAnnotations no DTO do request. Com `[ApiController]`, o ASP.NET Core rejeita o request inválido com 400 e `ValidationProblemDetails` antes da action, e o handler recebe só entrada bem formada.

Validação que depende de estado ou de banco (e-mail já cadastrado, estoque, status do pedido) é regra de negócio e fica na entidade ou no handler, devolvendo `Result` (`domain-rich-entities`).

**Errado:**

```csharp
public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
{
    if (request.CustomerId == Guid.Empty)
        return Error.Validation("Order.CustomerRequired", "Customer is required");
    if (request.Items is null || request.Items.Count == 0)
        return Error.Validation("Order.ItemsRequired", "Order must have items");
    if (request.Notes?.Length > 500)
        return Error.Validation("Order.NotesTooLong", "Notes too long");
}
```

**Certo:**

```csharp
public sealed record CreateOrderRequest(
    [Required] Guid? CustomerId,
    [Required, MinLength(1)] IReadOnlyList<CreateOrderItemRequest> Items,
    [StringLength(500)] string? Notes);

public sealed record CreateOrderItemRequest(
    [Required] Guid? ProductId,
    [Range(1, 1000)] int Quantity);
```

```csharp
[HttpPost]
public async Task<IActionResult> Create(CreateOrderRequest request, CancellationToken ct)
{
    var command = new CreateOrderCommand(
        request.CustomerId.Value,
        request.Items.Select(i => new OrderItemInput(i.ProductId.Value, i.Quantity)).ToList(),
        request.Notes);

    var result = await sender.Send(command, ct);
    return result.Match(id => CreatedAtAction(nameof(GetById), new { id }, id), error => this.ToProblem(error));
}
```

Tipos de valor obrigatórios (`Guid`, `int`, `DateTime`) são declarados como nullable no request para que `[Required]` funcione; o `.Value` na montagem do command é seguro porque a validação já rodou. Regra que cruza dois campos do mesmo request (data final depois da inicial) usa `IValidatableObject` no próprio DTO. Mensagens de validação em inglês.
