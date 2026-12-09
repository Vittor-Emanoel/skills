---
title: Todo o código em inglês
impact: CRITICAL
tags: naming, language
---

## Código em inglês

Identificadores, nomes de arquivo, mensagens de erro, códigos de erro, logs, nomes de tabela e coluna e nomes de teste são escritos em inglês, mesmo quando o produto é em português.

**Errado:**

```csharp
public sealed class Pedido { public decimal ValorTotal { get; private set; } }
return Error.NotFound("Pedido.NaoEncontrado", "Pedido não encontrado");
logger.LogInformation("Pedido {Id} criado", pedido.Id);
```

**Certo:**

```csharp
public sealed class Order { public decimal Total { get; private set; } }
return Error.NotFound("Order.NotFound", "Order was not found");
logger.LogInformation("Order {OrderId} created", order.Id);
```

Texto exibido ao usuário final em outro idioma vem de resources/localização, nunca de string no código.
