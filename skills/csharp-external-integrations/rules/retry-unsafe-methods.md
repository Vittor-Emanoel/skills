---
title: POST, PUT, PATCH e DELETE só têm retry com chave de idempotência
impact: CRITICAL
tags: retry, idempotency, http-methods
---

## Retry em método que altera estado

Por padrão, o resilience handler faz retry em qualquer método. Num POST, o timeout pode acontecer *depois* do provedor ter processado o pedido: o retry cria a cobrança, o envio ou o registro duas vezes. Desligue o retry para métodos que alteram estado, a não ser que a API aceite chave de idempotência e você a envie.

**Errado:**

```csharp
services.AddHttpClient<IPaymentGateway, PaymentGateway>()
    .AddStandardResilienceHandler();

await client.PostAsJsonAsync("charges", charge, ct);
```

**Certo, sem idempotência no provedor:**

```csharp
services.AddHttpClient<IPaymentGateway, PaymentGateway>()
    .AddStandardResilienceHandler(options => options.Retry.DisableForUnsafeHttpMethods());
```

**Certo, com chave de idempotência:**

```csharp
using (var request = new HttpRequestMessage(HttpMethod.Post, "charges"))
{
    request.Headers.Add("Idempotency-Key", $"{payment.Id}:{payment.Attempt}");
    request.Content = JsonContent.Create(charge);

    using (var response = await client.SendAsync(request, ct))
    {
        ...
    }
}
```

A chave é estável para a mesma operação (derivada do id do registro, não um `Guid.NewGuid()` por tentativa). Sem retry no HTTP, a garantia de entrega vem do job idempotente que chama a integração (`retry-long-delays-in-jobs` e `job-idempotent` do `backend-csharp`).
