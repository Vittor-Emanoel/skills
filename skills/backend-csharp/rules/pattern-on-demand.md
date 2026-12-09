---
title: Padrão e interface só quando existe variação real ou fronteira de I/O
impact: MEDIUM-HIGH
tags: design-patterns, abstractions, interfaces
---

## Padrão sob demanda

Uma interface ou padrão existe por um motivo concreto: mais de uma implementação (strategy), fronteira de I/O que o teste precisa trocar (repository, clock, e-mail, gateway) ou contrato entre camadas. Interface para toda classe, `IOrderService` com uma implementação só, `Manager`/`Helper`/`Processor` intermediários e factory para criar um tipo que só tem um jeito de ser criado adicionam pulos sem valor.

**Errado:**

```csharp
public interface IOrderTotalCalculator { decimal Calculate(Order order); }
public sealed class OrderTotalCalculator : IOrderTotalCalculator { ... }

public interface IOrderTotalCalculatorFactory { IOrderTotalCalculator Create(); }
public sealed class OrderTotalCalculatorFactory : IOrderTotalCalculatorFactory
{
    public IOrderTotalCalculator Create() => new OrderTotalCalculator();
}
```

**Certo:**

```csharp
public decimal Total => _items.Sum(i => i.Price * i.Quantity);
```

Pergunte antes de criar a abstração: qual é a segunda implementação, ou qual I/O este teste precisa isolar? Sem resposta, use a classe concreta. Repository, Unit of Work, Strategy e Factory são as ferramentas do projeto, cada uma para o seu problema (`data-aggregate-repositories`, `data-unit-of-work`, `pattern-strategy`, `pattern-factory`).
