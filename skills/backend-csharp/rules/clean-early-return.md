---
title: Guard clauses e retorno cedo no lugar de if aninhado
impact: CRITICAL
tags: readability, control-flow
---

## Retorno cedo

Trate os casos de falha primeiro e retorne. O caminho feliz fica no nível zero de indentação, no fim do método.

**Errado:**

```csharp
if (order is not null)
{
    if (order.Status == OrderStatus.Pending)
    {
        if (request.Amount > 0)
        {
            order.Pay(request.Amount);
            await unitOfWork.CommitAsync(ct);
            return Result.Success();
        }
        return OrderErrors.InvalidAmount;
    }
    return OrderErrors.NotPending;
}
return OrderErrors.NotFound;
```

**Certo:**

```csharp
if (order is null)
    return OrderErrors.NotFound;

var payment = order.Pay(request.Amount);
if (payment.IsFailure)
    return payment.Error;

await unitOfWork.CommitAsync(ct);
return Result.Success();
```

A checagem de estado (`NotPending`, `InvalidAmount`) pertence à entidade (`domain-rich-entities`), não ao handler. Use `ArgumentNullException.ThrowIfNull` e `ArgumentException.ThrowIfNullOrWhiteSpace` para erro de programação.
