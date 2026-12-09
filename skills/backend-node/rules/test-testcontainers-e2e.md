---
title: Integração e e2e com Testcontainers
impact: HIGH
tags: testing, testcontainers, e2e, docker
---

## Integração e e2e com Testcontainers

SQL, migrations, cache e busca só são provados contra infraestrutura de verdade. Testes de integração e e2e sobem PostgreSQL/MariaDB, Redis e OpenSearch com Testcontainers (mesma versão de produção), rodam as migrations e chamam a aplicação via `app.inject`. Mockar o driver, usar SQLite ou banco em memória no lugar do real testa o mock.

**Errado:**

```ts
vi.mock('pg')
const db = drizzle(new Database(':memory:'))
```

**Certo:**

```ts
let container: StartedPostgreSqlContainer
let app: FastifyInstance

beforeAll(async () => {
  container = await new PostgreSqlContainer('postgres:16-alpine').start()
  const pool = new Pool({ connectionString: container.getConnectionUri() })
  await migrate(drizzle(pool), { migrationsFolder: 'drizzle' })
  app = await buildApp({ databaseUrl: container.getConnectionUri() })
}, 60_000)

afterAll(async () => {
  await app.close()
  await container.stop()
})

it('creates an order and returns 201', async () => {
  const response = await app.inject({ method: 'POST', url: '/orders', payload: validOrderBody() })

  expect(response.statusCode).toBe(201)
  expect(await countOrders()).toBe(1)
})
```

Cada teste prepara os próprios dados e não depende de ordem (truncate entre testes ou dados isolados por tenant). Regra de negócio continua coberta por unitário. Crie os testes, mas não rode a suíte: informe quais foram criados e o comando.
