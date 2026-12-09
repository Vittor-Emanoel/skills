---
title: Controller só monta o request, chama Send e mapeia o Result
impact: CRITICAL
tags: architecture, controllers, mediatr
---

## Controller fino

Uma action tem três passos: montar o command ou a query, chamar `sender.Send` e converter o `Result` em resposta HTTP. Regra de negócio, acesso a dados, validação manual e try/catch não ficam no controller.

**Errado:**

```csharp
[HttpPost]
public async Task<IActionResult> Create(CreateOrderRequest request)
{
    if (request.Items.Count == 0)
        return BadRequest("Order must have items");

    try
    {
        var customer = await _db.Customers.FindAsync(request.CustomerId);
        if (customer is null) return NotFound();

        var order = new Order { CustomerId = customer.Id, Items = request.Items };
        _db.Orders.Add(order);
        await _db.SaveChangesAsync();
        return Ok(order);
    }
    catch (Exception ex)
    {
        return StatusCode(500, ex.Message);
    }
}
```

**Certo:**

```csharp
[ApiController]
[Route("api/orders")]
public sealed class OrdersController(ISender sender) : ControllerBase
{
    [HttpPost]
    [ProducesResponseType<Guid>(StatusCodes.Status201Created)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> Create(CreateOrderRequest request, CancellationToken ct)
    {
        var result = await sender.Send(new CreateOrderCommand(request.CustomerId, request.Items), ct);

        return result.Match(
            id => CreatedAtAction(nameof(GetById), new { id }, id),
            error => this.ToProblem(error));
    }
}
```

Exceções inesperadas são tratadas por um `IExceptionHandler` global que devolve ProblemDetails 500 sem vazar a mensagem. Nunca devolva a entidade de domínio: devolva o DTO da query ou o id criado. Para detalhes de semântica HTTP e OpenAPI, use o skill `dotnet-webapi` do dotnet/skills.
