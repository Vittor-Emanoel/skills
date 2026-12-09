---
title: Nomes curtos e diretos, no vocabulário do domínio
impact: CRITICAL
tags: naming, readability
---

## Nomes simples

Use a palavra mais curta que diga o que a coisa é, no vocabulário do domínio. Sufixos técnicos empilhados (`Manager`, `Helper`, `Processor`, `Data`, `Info`) e prefixos redundantes deixam o código pesado sem acrescentar nada.

**Errado:**

```csharp
public sealed class OrderProcessingManagerService { }
var listOfActiveCustomerOrdersData = orders.Where(o => o.IsActive).ToList();
public Task<Result> ExecuteCreateNewOrderOperationAsync(...);
```

**Certo:**

```csharp
public sealed class OrderService { }
var activeOrders = orders.Where(o => o.IsActive).ToList();
public Task<Result> CreateAsync(...);
```

Siga as convenções do .NET: PascalCase para tipos e membros, `I` só em interfaces, sufixo `Async` em métodos assíncronos. Prefixo de campo privado (`_field`, `field`, `m_field`) segue o que o projeto já usa; copie o estilo dos arquivos vizinhos. Casos de uso seguem `CreateOrderCommand` / `CreateOrderCommandHandler`, `GetOrderByIdQuery`.
