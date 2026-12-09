---
title: Log estruturado por chamada, sem segredo nem dado pessoal
impact: MEDIUM
tags: logging, observability, security
---

## Logs da integração

Quando uma integração falha, a primeira pergunta é "o que mandamos e o que o parceiro respondeu". Logue cada chamada com campos estruturados: nome da integração, método, rota (sem query string sensível), status, duração, tentativa e id de correlação. Nunca logue token, API key, header `Authorization`, corpo com dado pessoal ou cartão.

**Errado:**

```csharp
logger.LogInformation($"Calling {client.BaseAddress}{path} with token {token} body {JsonSerializer.Serialize(payload)}");
logger.LogError(ex.ToString());
```

**Certo:**

```csharp
logger.LogWarning(
    "Partner call {Integration} {Method} {Route} failed with {StatusCode} after {ElapsedMs} ms",
    "partner", "POST", "v1/events", (int)response.StatusCode, elapsed.TotalMilliseconds);

logger.LogError(ex, "Partner call {Integration} failed for execution {ExecutionId}", "partner", executionId);
```

Use message template (nunca interpolação `$""`), passe a exceção como primeiro argumento e mantenha o mesmo nome de propriedade em todas as integrações. Os logs e métricas de `HttpClient` e do resilience handler (tentativas, circuito aberto) já saem pelo `ILogger`/OpenTelemetry: habilite em vez de recriar. Quando o histórico de envios importa para o negócio, grave uma tabela de execuções (status, código HTTP, tentativa, data) em vez de depender só do log.
