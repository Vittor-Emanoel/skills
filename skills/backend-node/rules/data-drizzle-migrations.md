---
title: Migrations com Drizzle, sem índices desnecessários
impact: CRITICAL
tags: drizzle, migrations
---

## Migrations com Drizzle

O schema TypeScript do Drizzle é a fonte da verdade; a migration é gerada (`drizzle-kit generate`), revisada e versionada. Nunca editar migration já aplicada: crie outra. Nunca rodar migration em banco compartilhado sem o usuário pedir. Não crie índice sem necessidade comprovada por uma consulta real (chave primária, unique de regra de negócio e FK usada em join já cobrem a maioria dos casos). Tabelas e colunas em `snake_case` e inglês.

**Errado:**

```ts
export const orders = pgTable('orders', {
  id: uuid('id').primaryKey(),
  notes: text('notes'),
  createdAt: timestamp('created_at'),
}, (t) => [
  index('orders_notes_idx').on(t.notes),
  index('orders_created_at_idx').on(t.createdAt),
])
```

**Certo:**

```ts
export const orders = pgTable('orders', {
  id: uuid('id').primaryKey().defaultRandom(),
  customerId: uuid('customer_id').notNull().references(() => customers.id),
  status: text('status').notNull().default('pending'),
  total: numeric('total', { precision: 12, scale: 2 }).notNull(),
  createdAt: timestamp('created_at').notNull().defaultNow(),
})
```

Retrocompatível por padrão (`arch-backward-compatible`): coluna nova nullable ou com default; remoção em duas migrations. O dialeto segue o projeto: `drizzle-orm/pg-core` para PostgreSQL, `drizzle-orm/mysql-core` para MariaDB; o mesmo código de aplicação não mistura os dois no mesmo repository.
