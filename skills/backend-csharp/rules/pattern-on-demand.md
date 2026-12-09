---
title: Padrão e interface só quando existe variação real ou fronteira de I/O
impact: MEDIUM-HIGH
tags: design-patterns, abstractions, interfaces
---

## Padrão sob demanda

Serviços são sempre consumidos por interface pelo container (`arch-dependency-inversion`). O que não se cria sem motivo é uma *camada extra*: factory para um tipo que só tem um jeito de ser criado, `Manager`/`Helper`/`Processor` que só repassam a chamada, wrapper de wrapper, ou serviço para uma regra que pertence à entidade.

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

Regra de cálculo sobre os dados da própria entidade é membro da entidade, não serviço. Antes de criar factory, strategy ou classe intermediária, pergunte qual problema ela resolve agora; sem resposta, não crie. Repository, Unit of Work, Strategy e Factory são as ferramentas do projeto, cada uma para o seu problema (`data-aggregate-repositories`, `data-unit-of-work`, `pattern-strategy`, `pattern-factory`).
