---
title: Migrations retrocompatíveis, revisadas e sem índice sem necessidade
impact: HIGH
tags: migrations, fluentmigrator, indexes, compatibility
---

## Migrations

Use a ferramenta de migration que o projeto já tem (FluentMigrator por padrão em projetos com Dapper; `dotnet ef migrations` em projetos com EF Core). Cada migration tem versão única baseada em data e hora (`yyyyMMddHHmm`), nome descritivo em inglês (`AddOrderDiscountColumn`) e fica na pasta do ano, como as demais. Nunca edite uma migration que já foi aplicada em outro ambiente: crie outra.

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
[Migration(202612091400)]
public sealed class ChangeOrders : Migration
{
    public override void Up()
    {
        Rename.Column("total").OnTable("orders").To("total_amount");
        Alter.Table("orders").AddColumn("tenant").AsString(50).NotNullable();
        Create.Index("ix_orders_notes").OnTable("orders").OnColumn("notes");
        Create.Index("ix_orders_created_at").OnTable("orders").OnColumn("created_at");
    }

    public override void Down() { }
}
```

**Certo:**

```csharp
[Migration(202612091400)]
public sealed class AddOrderDiscountColumn : Migration
{
    public override void Up()
    {
        Alter.Table("orders")
            .AddColumn("discount").AsDecimal(18, 2).Nullable();
    }

    public override void Down()
    {
        Delete.Column("discount").FromTable("orders");
    }
}
```

`Down()` desfaz exatamente o `Up()`. Backfill de muitos dados roda em lotes ou como job, não dentro da migration. Índice necessário em tabela grande é criado de forma online (`ALGORITHM=INPLACE, LOCK=NONE` no MySQL/MariaDB, `CONCURRENTLY` no Postgres) via `Execute.Sql`. Migration nunca é rodada pelo agente em banco compartilhado.
