---
title: Cliente testado com handler fake; resiliência testada contra servidor simulado
impact: MEDIUM
tags: testing, xunit, wiremock, httpclient
---

## Testes da integração

O cliente tem teste unitário com um `HttpMessageHandler` fake que devolve respostas fixas: sucesso, cada erro mapeado e resposta inválida. A configuração de resiliência (quantas tentativas, em quais status, respeito ao `Retry-After`) é testada montando o `ServiceCollection` real contra um servidor simulado (WireMock.Net). Nunca chame a API real do parceiro em teste automatizado.

**Errado:**

```csharp
[Fact]
public async Task Test()
{
    var client = new PartnerClient(new HttpClient { BaseAddress = new Uri("https://api.partner.com/") });
    var result = await client.SendEventAsync(new PartnerEvent(...), CancellationToken.None);
    Assert.True(result.IsSuccess);
}
```

**Certo:**

```csharp
public sealed class PartnerClientTests
{
    [Fact]
    public async Task SendEventAsync_WhenPartnerReturnsConflict_ReturnsDuplicate()
    {
        var handler = new FakeHttpMessageHandler(HttpStatusCode.Conflict);
        var client = new PartnerClient(new HttpClient(handler) { BaseAddress = new Uri("https://partner.test/") });

        var result = await client.SendEventAsync(PartnerEventFactory.Valid(), CancellationToken.None);

        Assert.Equal(PartnerErrors.Duplicate, result.Error);
    }
}
```

```csharp
public sealed class PartnerResilienceTests : IDisposable
{
    private readonly WireMockServer _server = WireMockServer.Start();

    [Fact]
    public async Task SendEventAsync_WhenPartnerFailsTwiceThenSucceeds_RetriesAndSucceeds()
    {
        _server.Given(Request.Create().WithPath("/v1/events").UsingPost())
            .InScenario("flaky").WillSetStateTo("second").RespondWith(Response.Create().WithStatusCode(503));
        _server.Given(Request.Create().WithPath("/v1/events").UsingPost())
            .InScenario("flaky").WhenStateIs("second").WillSetStateTo("third").RespondWith(Response.Create().WithStatusCode(503));
        _server.Given(Request.Create().WithPath("/v1/events").UsingPost())
            .InScenario("flaky").WhenStateIs("third").RespondWith(Response.Create().WithStatusCode(200).WithBodyAsJson(new { id = "evt_1" }));

        var client = TestServices.CreatePartnerClientWithRetries(_server.Url!);

        var result = await client.SendEventAsync(PartnerEventFactory.Valid(), CancellationToken.None);

        Assert.True(result.IsSuccess);
        Assert.Equal(3, _server.LogEntries.Count());
    }

    public void Dispose() => _server.Stop();
}
```

Nos testes de resiliência, reduza os delays pelas options (`Delay = TimeSpan.Zero`) para o teste rodar em milissegundos. Cubra também: 400 não tem retry, POST sem idempotência não tem retry e o circuito abre depois da taxa de falha configurada.
