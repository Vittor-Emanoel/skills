---
title: Webhook recebido - valide a assinatura, responda rápido, processe em job idempotente
impact: HIGH
tags: webhooks, security, hmac, hangfire, idempotency
---

## Webhook recebido

O endpoint de webhook é público. Antes de qualquer coisa, valide a assinatura do provedor (HMAC sobre o corpo bruto, com o segredo dele). Depois grave o evento e responda 2xx em milissegundos; o processamento vai para um job. Provedores reenviam quando a resposta demora ou falha, então o mesmo evento chega mais de uma vez.

**Errado:**

```csharp
[HttpPost("webhooks/partner")]
public async Task<IActionResult> Receive([FromBody] PartnerWebhook payload, CancellationToken ct)
{
    await sender.Send(new ProcessPartnerPaymentCommand(payload.PaymentId), ct);
    await email.SendAsync(payload.CustomerEmail, "Payment received", ct);
    return Ok();
}
```

**Certo:**

```csharp
[HttpPost("webhooks/partner")]
public async Task<IActionResult> Receive(CancellationToken ct)
{
    string body;
    using (var reader = new StreamReader(Request.Body, Encoding.UTF8))
    {
        body = await reader.ReadToEndAsync(ct);
    }

    if (!signatures.IsValid(body, Request.Headers["X-Partner-Signature"]))
        return Unauthorized();

    var result = await sender.Send(new RegisterPartnerWebhookCommand(body), ct);
    return result.IsSuccess ? Accepted() : this.ToProblem(result.Error!);
}
```

```csharp
internal sealed class PartnerSignatureValidator(IOptions<PartnerOptions> options) : IPartnerSignatureValidator
{
    public bool IsValid(string body, string? signature)
    {
        if (string.IsNullOrEmpty(signature))
            return false;

        var key = Encoding.UTF8.GetBytes(options.Value.WebhookSecret);
        var expected = HMACSHA256.HashData(key, Encoding.UTF8.GetBytes(body));
        var received = Convert.FromHexString(signature);

        return CryptographicOperations.FixedTimeEquals(expected, received);
    }
}
```

O command grava o evento com o id do provedor numa tabela com constraint única (o duplicado é ignorado, mas responde 2xx) e enfileira o job que processa. Compare assinaturas com `CryptographicOperations.FixedTimeEquals`, nunca com `==`. Rejeite evento com timestamp muito antigo quando o provedor manda um (proteção contra replay). Bytes sempre em UTF-8.
