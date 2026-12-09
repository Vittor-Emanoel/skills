---
title: Contrato externo traduzido na fronteira, falha devolvida como Result
impact: HIGH
tags: anti-corruption, dto, result-pattern, errors
---

## Tradução na fronteira

Os DTOs da API externa (nomes, enums, formato de data, códigos de erro do parceiro) ficam `internal` em `Infrastructure`, dentro do cliente. A interface que a `Application` consome fala a língua do domínio e devolve `Result`. Assim, quando o parceiro muda a API, só o cliente muda.

**Errado:**

```csharp
public interface IPartnerClient
{
    Task<HttpResponseMessage> PostAsync(PartnerApiV2EventPayload payload);
}

var response = await partner.PostAsync(payload);
if ((int)response.StatusCode == 422 && (await response.Content.ReadAsStringAsync()).Contains("duplicate"))
    ...
```

**Certo:**

```csharp
public interface IPartnerClient
{
    Task<Result<PartnerEventId>> SendEventAsync(PartnerEvent partnerEvent, CancellationToken ct);
}

internal static class PartnerErrors
{
    public static readonly Error Duplicate = Error.Conflict("Partner.Duplicate", "Event was already sent to the partner");
    public static readonly Error InvalidResponse = Error.Failure("Partner.InvalidResponse", "Partner returned an unexpected response");
    public static readonly Error Unavailable = Error.Failure("Partner.Unavailable", "Partner is unavailable");

    public static Error FromStatus(HttpStatusCode status) => status switch
    {
        HttpStatusCode.Conflict or HttpStatusCode.UnprocessableEntity => Duplicate,
        _ when (int)status >= 500 => Unavailable,
        _ => Error.Failure("Partner.Rejected", $"Partner rejected the request with status {(int)status}"),
    };
}
```

Leia a resposta com o tipo do contrato (`ReadFromJsonAsync<T>`), valide os campos obrigatórios e converta. Nunca devolva `HttpResponseMessage`, `JsonElement` ou o DTO do parceiro para fora do cliente. Exceção de rede que sobrou depois do retry (`HttpRequestException`, `TimeoutRejectedException`, `BrokenCircuitException`) vira `PartnerErrors.Unavailable`, que o job trata como transitório.
