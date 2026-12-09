---
title: Nullable habilitado, sem ! para calar o compilador
impact: MEDIUM
tags: nullable, null-safety
---

## Nullable honesto

`<Nullable>enable</Nullable>` e `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` (ou pelo menos os warnings de nullable como erro) ficam ligados em todos os projetos. Quando o compilador avisa que algo pode ser `null`, trate o caso: `null!`, `!` e `= default!` escondem um `NullReferenceException` futuro.

**Errado:**

```csharp
public string Name { get; set; } = null!;

var customer = await customers.GetByIdAsync(id, ct);
return customer!.Email;

#pragma warning disable CS8602
```

**Certo:**

```csharp
public required string Name { get; init; }

var customer = await customers.GetByIdAsync(id, ct);
if (customer is null)
    return CustomerErrors.NotFound;

return customer.Email;
```

Use `required` para propriedades obrigatórias, `is null` / `is not null` para checagem e `?? throw` só para configuração obrigatória na inicialização. Para `Nullable<T>` já validado (`[Required] Guid?` no request), use `.Value`, não `!`. Exceção: em projeto com EF, a propriedade de navegação e o construtor privado do EF podem usar `= null!`, porque o EF preenche o valor.
