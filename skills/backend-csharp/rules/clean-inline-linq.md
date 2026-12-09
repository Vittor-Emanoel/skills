---
title: LINQ e checagens simples inline; helper reutilizável vai para a camada certa
impact: CRITICAL
tags: functions, linq, readability
---

## LINQ inline

`Where`, `Select`, `Any`, `Sum` simples e checagens de uma linha ficam onde são usados. Embrulhar cada um num método privado (`GetActiveItems`, `IsValidNumber`, `MapToDto`) obriga a pular pelo arquivo para ler uma linha.

**Errado:**

```csharp
private static bool HasItems(Order order) => order.Items.Count > 0;
private static decimal CalculateTotal(IEnumerable<OrderItem> items) => items.Sum(i => i.Price * i.Quantity);
private static IEnumerable<OrderItem> GetPaidItems(Order order) => order.Items.Where(i => i.IsPaid);

var total = HasItems(order) ? CalculateTotal(GetPaidItems(order)) : 0;
```

**Certo:**

```csharp
var total = order.Items
    .Where(i => i.IsPaid)
    .Sum(i => i.Price * i.Quantity);
```

Um método só ganha nome quando é reutilizado ou carrega regra de domínio. Regra de domínio vira membro da entidade (`order.Total`); utilitário genérico vai para um tipo de extensão compartilhado, com teste. Evite chamadas aninhadas `A(B(C(x)))`: dê nome ao resultado intermediário.
