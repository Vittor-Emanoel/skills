---
title: URL, credenciais e limites em options validadas; segredo fora do repositório
impact: HIGH
tags: configuration, options, secrets
---

## Options validadas

URL base, credenciais, timeouts, número de tentativas e limites de cada integração ficam numa classe de options ligada a uma seção de configuração e validada na inicialização. Configuração errada derruba a aplicação no start, não na primeira chamada às 3h da manhã. URL e chave escritas no código impedem trocar por ambiente.

**Errado:**

```csharp
client.BaseAddress = new Uri("https://api.partner.com/");
client.DefaultRequestHeaders.Add("X-Api-Key", configuration["PartnerKey"]);
```

**Certo:**

```csharp
public sealed class PartnerOptions
{
    public const string Section = "Integrations:Partner";

    [Required, Url]
    public required Uri BaseUrl { get; init; }

    [Required]
    public required string ApiKey { get; init; }

    [Range(1, 60)]
    public int AttemptTimeoutSeconds { get; init; } = 10;

    [Range(0, 5)]
    public int MaxRetryAttempts { get; init; } = 3;
}
```

```csharp
services.AddOptions<PartnerOptions>()
    .BindConfiguration(PartnerOptions.Section)
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

Segredos (API key, client secret, certificado) vêm de user secrets em desenvolvimento e de variável de ambiente ou cofre (Key Vault, Secrets Manager) em produção, nunca de `appsettings.json` versionado. Mudar timeout ou tentativas não deve exigir deploy de código.
