---
title: Mapeamento em IEntityTypeConfiguration, sem data annotations no domínio
impact: HIGH
tags: ef-core, mapping, migrations
---

## Configuração do EF fora do domínio

Mapeamento de tabela, colunas, chaves, índices e value objects fica numa classe `IEntityTypeConfiguration<T>` por entidade, em `Infrastructure`. Atributos como `[Table]`, `[Column]` e `[Required]` na entidade acoplam o domínio ao EF, e um `OnModelCreating` gigante vira ponto de conflito.

**Errado:**

```csharp
[Table("orders")]
public class Order
{
    [Key] public Guid Id { get; set; }
    [Required, MaxLength(200)] public string Description { get; set; } = "";
}
```

**Certo:**

```csharp
internal sealed class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.ToTable("orders");
        builder.HasKey(o => o.Id);
        builder.Property(o => o.Description).HasMaxLength(200).IsRequired();
        builder.Property(o => o.Status).HasConversion<string>().HasMaxLength(30);
        builder.HasMany(o => o.Items).WithOne().HasForeignKey(i => i.OrderId);
    }
}
```

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder) =>
    modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
```

Índice só entra na configuração quando existe necessidade comprovada. Regras de migration (retrocompatibilidade, índices) em `data-migrations`.
