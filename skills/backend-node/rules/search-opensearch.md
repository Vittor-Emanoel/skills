---
title: Busca no OpenSearch, banco continua sendo a fonte da verdade
impact: HIGH
tags: opensearch, search
---

## Busca com OpenSearch

Busca textual, filtros facetados e ranking vão para o OpenSearch; o banco relacional continua sendo a fonte da verdade. O índice é derivado: atualizado depois do commit (`data-after-commit-effects`) por evento ou job, com reindexação possível a partir do banco. `LIKE '%termo%'` em tabela grande não é busca.

**Errado:**

```ts
const rows = await db.select().from(products).where(like(products.name, `%${q}%`))
```

**Certo:**

```ts
export const makeProductSearch = (client: Client) => ({
  async search(q: string, page: number, size: number) {
    const { body } = await client.search({
      index: 'products-v1',
      from: (page - 1) * size,
      size,
      body: { query: { multi_match: { query: q, fields: ['name^3', 'description'] } } },
    })
    return body.hits.hits.map((h) => ({ id: h._id, ...h._source }))
  },
  index: (product: ProductDoc) => client.index({ index: 'products-v1', id: product.id, body: product }),
})
```

O índice tem versão no nome (`products-v1`) e alias para reindexar sem downtime; mapping explícito, sem dynamic mapping em produção. O índice guarda só o que a busca precisa; detalhes completos vêm do banco pelos ids. Falha do OpenSearch não derruba escrita: registre e reprocesse.
