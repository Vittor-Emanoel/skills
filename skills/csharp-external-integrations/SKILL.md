---
name: csharp-external-integrations
description: Regras para integrações externas em C# / .NET - HttpClient, retry, timeout, circuit breaker, rate limit e webhooks. Use ao criar, revisar ou depurar chamadas a APIs de terceiros, configurar resiliência (Polly, Microsoft.Extensions.Http.Resilience) ou receber webhooks.
license: MIT
metadata:
  author: vittor-emanoel
  version: "0.1.0"
---

# Integrações externas em C#

Regras para chamar e receber APIs de terceiros com segurança, ordenadas por impacto. Complementa o `backend-csharp`: as regras de código limpo, DI, Result pattern, `using` com bloco e Hangfire de lá também valem aqui.

## Stack padrão

O `.csproj` e o `Directory.Packages.props` são a fonte da verdade. Quando o projeto ainda não definiu, use:

- Cliente: typed client com `AddHttpClient<IInterface, Implementation>`
- Resiliência: `Microsoft.Extensions.Http.Resilience` (Polly v8). `Microsoft.Extensions.Http.Polly` (`AddPolicyHandler`) está obsoleto: não use em código novo e migre quando mexer na integração
- Configuração: `IOptions<T>` validado na inicialização
- Retry longo (minutos ou horas): job do Hangfire
- Testes: xUnit + Moq, com `HttpMessageHandler` fake ou WireMock.Net

## Como aplicar

1. Antes de escrever, descubra o contrato da API externa: limites de requisição (rate limit), se o endpoint é idempotente ou aceita chave de idempotência, códigos de erro e se manda `Retry-After`.
2. Toda integração nova sai com: typed client, options validadas, resiliência configurada explicitamente, logs estruturados e teste do cliente.
3. Ao revisar, a revisão termina quando cada integração alterada foi checada contra cada regra aplicável.

## Categorias por prioridade

| Prioridade | Categoria | Impacto | Prefixo |
|---|---|---|---|
| 1 | Retry | CRITICAL | `retry-` |
| 2 | Limites e timeouts | CRITICAL | `limit-` |
| 3 | Cliente HTTP | HIGH | `client-` |
| 4 | Webhooks recebidos | HIGH | `inbound-` |
| 5 | Observabilidade | MEDIUM | `obs-` |
| 6 | Testes | MEDIUM | `test-` |

## Referência rápida

### 1. Retry (CRITICAL)

- `retry-resilience-handler`: um único resilience handler por cliente, com `Microsoft.Extensions.Http.Resilience`
- `retry-transient-only`: retry só para falha transitória (5xx, 408, 429, erro de rede, timeout)
- `retry-backoff-jitter`: backoff exponencial com jitter, delays em segundos, respeitando `Retry-After`
- `retry-unsafe-methods`: POST/PUT/PATCH/DELETE só têm retry com chave de idempotência
- `retry-long-delays-in-jobs`: retry de minutos ou horas é do Hangfire, não do pipeline HTTP

### 2. Limites e timeouts (CRITICAL)

- `limit-timeouts`: timeout por tentativa, timeout total e `CancellationToken` coerentes entre si
- `limit-circuit-breaker`: circuit breaker para parar de insistir num serviço fora do ar
- `limit-rate-limits`: respeite a cota do provedor com limite de concorrência e de taxa

### 3. Cliente HTTP (HIGH)

- `client-typed-client`: typed client injetado, nunca `new HttpClient()`
- `client-options-validated`: URL, credenciais e limites em options validadas; segredo fora do repositório
- `client-boundary-mapping`: contrato externo traduzido na fronteira, falha devolvida como `Result`

### 4. Webhooks recebidos (HIGH)

- `inbound-webhooks`: valide a assinatura, responda rápido, processe em job idempotente

### 5. Observabilidade (MEDIUM)

- `obs-structured-logs`: log estruturado por chamada, sem segredo nem dado pessoal

### 6. Testes (MEDIUM)

- `test-http-client`: cliente testado com handler fake; resiliência testada contra servidor simulado

## Detalhe das regras

Cada regra tem um arquivo em `rules/<id>.md` com o motivo, exemplo errado, exemplo certo e exceções. Leia o arquivo quando a referência rápida não resolver o caso, por exemplo `rules/retry-long-delays-in-jobs.md`.
