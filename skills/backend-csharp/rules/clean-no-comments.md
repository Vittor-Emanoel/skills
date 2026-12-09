---
title: Código autoexplicativo, sem comentários
impact: CRITICAL
tags: comments, readability, xml-docs
---

## Sem comentários

O código se explica pelos nomes e pela estrutura. Quando um trecho parece precisar de comentário, renomeie ou extraia um nome. Isso vale também para XML docs (`/// <summary>`) que só repetem o nome do membro e para `#region`.

**Errado:**

```csharp
/// <summary>
/// Creates an order.
/// </summary>
public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
{
    // Get the customer
    var customer = await customers.GetByIdAsync(request.CustomerId, ct);

    // Check if customer exists
    if (customer is null)
        return CustomerErrors.NotFound;

    #region Save
    // Save changes
    await unitOfWork.CommitAsync(ct);
    #endregion
}
```

**Certo:**

```csharp
public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
{
    var customer = await customers.GetByIdAsync(request.CustomerId, ct);
    if (customer is null)
        return CustomerErrors.NotFound;

    await unitOfWork.CommitAsync(ct);
}
```

Exceção: uma linha explicando um *porquê* que o código não mostra (workaround com link de issue, regra legal contraintuitiva), em inglês. XML docs só em biblioteca pública distribuída como pacote. Testes nunca têm comentários.
