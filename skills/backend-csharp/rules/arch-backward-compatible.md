---
title: Toda mudança é retrocompatível
impact: CRITICAL
tags: compatibility, api, contracts, deploy
---

## Retrocompatibilidade

Durante um deploy, versão nova e antiga rodam juntas, e clientes (front, apps mobile, integrações, jobs já enfileirados) continuam usando o contrato antigo por um tempo. Toda mudança precisa funcionar com quem ainda está na versão anterior.

**Errado:**

```csharp
public sealed record OrderResponse(Guid Id, decimal TotalAmount, OrderStatusDto State);

public async Task RunAsync(Guid orderId, bool notifyCustomer, CancellationToken ct) { }

[HttpGet("api/orders/{id}")]
public Task<IActionResult> Get(Guid id, [FromQuery, Required] string tenant) { }
```

Renomeou `Total` para `TotalAmount` e `Status` para `State`, mudou a assinatura de um job do Hangfire que já tem execuções enfileiradas e tornou obrigatório um parâmetro que os clientes atuais não mandam.

**Certo:**

```csharp
public sealed record OrderResponse(Guid Id, decimal Total, string Status, decimal? Discount = null);

public Task RunAsync(Guid orderId, CancellationToken ct) => RunAsync(orderId, notifyCustomer: true, ct);
public async Task RunAsync(Guid orderId, bool notifyCustomer, CancellationToken ct) { }

[HttpGet("api/orders/{id}")]
public Task<IActionResult> Get(Guid id, [FromQuery] string? tenant) { }
```

Regras:

- Contrato de API: adicione campos opcionais; não renomeie, não remova e não mude o tipo de campo existente. Mudança que quebra vira endpoint ou versão nova (`/v2`), e a antiga é marcada `[Obsolete]` antes de sair.
- Códigos de erro (`result-error-catalog`) e valores de enum serializados não mudam.
- Jobs do Hangfire: mantenha a assinatura antiga funcionando até as execuções antigas acabarem.
- Banco: mudanças em etapas (expand/contract), ver `data-migrations`.
- Interfaces públicas compartilhadas entre projetos: adicione membro novo, não altere o existente.
