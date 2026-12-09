---
title: Tenant definido uma vez por escopo, e todo acesso a dados filtrado por ele
impact: HIGH
tags: multi-tenant, security, unit-of-work, hangfire
---

## Contexto de tenant

Em sistema multi-tenant, o tenant (cliente, empresa) de cada operação vem de uma fonte confiável, é definido uma única vez no escopo e é repassado para todo repository. Query sem filtro de tenant ou tenant trocado no meio do escopo vaza dado de um cliente para outro.

- Em request HTTP: o tenant vem do usuário autenticado (claim), nunca de parâmetro do body ou da query string.
- Em job do Hangfire, consumer de fila ou rotina sem HTTP: o tenant é argumento do job e é definido no início da execução, antes de usar qualquer repository.
- Depois de definido, não muda. Tentar definir um tenant diferente no mesmo escopo é erro e lança exceção.
- Usar repository sem tenant definido lança exceção na hora, em vez de rodar a query sem filtro.

**Errado:**

```csharp
public async Task<Result> Handle(ArchiveConversationCommand request, CancellationToken ct)
{
    unitOfWork.SetTenant(request.ClientId);
    var conversation = await unitOfWork.Conversations.GetByIdAsync(request.ConversationId, ct);
}

const string sql = "SELECT id, subject FROM conversations WHERE id = @Id";
```

**Certo:**

```csharp
public sealed class ArchiveInactiveConversationsJob(ISender sender, ITenantContext tenant)
{
    public async Task RunAsync(int clientId, CancellationToken ct)
    {
        tenant.Set(clientId);
        await sender.Send(new ArchiveInactiveConversationsCommand(), ct);
    }
}
```

```csharp
const string sql = """
    SELECT id, subject
    FROM conversations
    WHERE client_id = @ClientId AND id = @Id
    """;

var conversation = await connection.QuerySingleOrDefaultAsync<ConversationResponse>(
    new CommandDefinition(sql, new { ClientId = clientId, Id = id }, transaction: transaction, cancellationToken: ct));
```

Rotina que percorre vários tenants processa um tenant por escopo (um job ou um scope de DI por tenant), em vez de trocar o tenant da mesma instância no meio do loop. Teste de integração cobre que um tenant não enxerga dado de outro.
