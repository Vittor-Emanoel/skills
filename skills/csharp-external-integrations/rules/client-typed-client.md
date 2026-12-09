---
title: Typed client injetado, nunca new HttpClient()
impact: HIGH
tags: httpclient, dependency-injection, ihttpclientfactory
---

## Typed client

Cada integração é uma interface na `Application` (`IPaymentGateway`) com implementação em `Infrastructure` registrada por `AddHttpClient<TInterface, TImplementation>`. O `IHttpClientFactory` reaproveita conexões e renova DNS. `new HttpClient()` por chamada esgota as portas do servidor (socket exhaustion); um `HttpClient` estático eterno não percebe mudança de DNS. Named client com string (`CreateClient("ExternalIntegrationSender")`) funciona, mas espalha o nome mágico e não tem tipo.

**Errado:**

```csharp
public async Task SendAsync(Payload payload)
{
    using (var client = new HttpClient())
    {
        client.DefaultRequestHeaders.Add("Authorization", "Bearer sk_live_123");
        await client.PostAsJsonAsync("https://api.partner.com/v1/events", payload);
    }
}
```

**Certo:**

```csharp
public interface IPartnerClient
{
    Task<Result<PartnerEventId>> SendEventAsync(PartnerEvent partnerEvent, CancellationToken ct);
}

internal sealed class PartnerClient(HttpClient client) : IPartnerClient
{
    public async Task<Result<PartnerEventId>> SendEventAsync(PartnerEvent partnerEvent, CancellationToken ct)
    {
        using (var response = await client.PostAsJsonAsync("v1/events", PartnerEventRequest.From(partnerEvent), ct))
        {
            if (!response.IsSuccessStatusCode)
                return PartnerErrors.FromStatus(response.StatusCode);

            var body = await response.Content.ReadFromJsonAsync<PartnerEventResponse>(ct);
            return body is null ? PartnerErrors.InvalidResponse : new PartnerEventId(body.Id);
        }
    }
}
```

```csharp
services.AddHttpClient<IPartnerClient, PartnerClient>((provider, client) =>
    {
        var options = provider.GetRequiredService<IOptions<PartnerOptions>>().Value;
        client.BaseAddress = options.BaseUrl;
        client.Timeout = Timeout.InfiniteTimeSpan;
    })
    .AddHttpMessageHandler<PartnerAuthenticationHandler>()
    .AddStandardResilienceHandler();
```

Autenticação (token, API key, renovação de OAuth) fica num `DelegatingHandler`, não espalhada pelos métodos. Typed client é transient: não guarde em singleton. Registre o handler de autenticação antes do resilience handler para que cada tentativa saia com o token atual.
