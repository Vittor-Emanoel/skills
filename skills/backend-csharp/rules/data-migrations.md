---
title: Migrations retrocompatíveis, revisadas e sem índice sem necessidade
impact: HIGH
tags: migrations, ef-core, indexes, compatibility
---

## Migrations

Gere com `dotnet ef migrations add <Name>`, com nome descritivo em inglês (`AddOrderDiscountColumn`), e revise o arquivo gerado antes do commit. Nunca edite uma migration que já foi aplicada em outro ambiente: crie outra.

**Índices só com necessidade comprovada.** Cada índice custa escrita, espaço e manutenção. Crie apenas quando existir uma consulta real e frequente que precise dele (filtro ou ordenação em tabela grande, constraint única de regra de negócio, chave estrangeira consultada por join). Não adicione índice "por precaução" nem um em cada coluna filtrável.

**Retrocompatível (expand/contract).** A versão anterior da aplicação precisa continuar rodando com o schema novo:

| Mudança | Como fazer |
|---|---|
| Coluna nova | Nullable ou com default; nunca `NOT NULL` sem default em tabela com dados |
| Renomear coluna | Criar a nova, copiar os dados, passar o código a usar as duas, remover a antiga numa migration posterior |
| Remover coluna | Primeiro o código para de usar; a remoção vem num deploy seguinte |
| Mudar tipo | Coluna nova com o tipo novo + backfill, nunca `ALTER COLUMN` destrutivo |

**Errado:**

```csharp
migrationBuilder.RenameColumn(name: "total", table: "orders", newName: "total_amount");
migrationBuilder.AddColumn<string>(name: "tenant", table: "orders", nullable: false);
migrationBuilder.CreateIndex(name: "ix_orders_notes", table: "orders", column: "notes");
migrationBuilder.CreateIndex(name: "ix_orders_created_at", table: "orders", column: "created_at");
```

**Certo:**

```csharp
migrationBuilder.AddColumn<decimal>(name: "discount", table: "orders", nullable: true);
migrationBuilder.AddColumn<string>(name: "tenant", table: "orders", maxLength: 50, nullable: false, defaultValue: "default");
```

Backfill de muitos dados roda em lotes ou como job, não dentro da migration. Em tabela grande, índice necessário em Postgres é criado com `CONCURRENTLY` (`migrationBuilder.Sql`, com `suppressTransaction: true`).
