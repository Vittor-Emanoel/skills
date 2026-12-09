---
name: backend-node
description: Regras de código para backend Node.js + TypeScript com Fastify, zod, Drizzle (PostgreSQL/MariaDB), vertical slice, Redis, OpenSearch, sharp, Docker e Vitest. Use ao escrever, revisar, refatorar ou testar rotas, casos de uso, persistência, cache, busca, env ou testes de uma API Node.
license: MIT
metadata:
  author: vittor-emanoel
  version: "0.1.0"
---

# Backend Node

Regras para backend Node + TypeScript, ordenadas por impacto. Cada regra existe porque o erro oposto aparece com frequência em código gerado por agente.

## Stack padrão

`package.json`, lockfile e a estrutura de `src/` são a fonte da verdade: siga as libs, versões e convenções que já existem. Quando o projeto ainda não definiu, use:

- HTTP: Fastify + `fastify-type-provider-zod`
- Validação: zod (body, query, params, resposta e env)
- Organização: vertical slice (`features/<feature>/<use-case>/`)
- Banco: PostgreSQL ou MariaDB com Drizzle (schema + migrations)
- Cache: Redis, só para leituras que juntam várias consultas
- Busca: OpenSearch
- Imagens: sharp
- Infra local: Docker + docker-compose
- Testes: Vitest; Testcontainers para integração e e2e

## Como aplicar

1. Antes de escrever, leia a árvore de `src/` e as regras CRITICAL e HIGH que tocam o que você vai mexer.
2. Todo caso de uso, hook ou função de domínio novo sai acompanhado do teste (unitário; integração/e2e quando toca SQL, cache, busca ou endpoint).
3. Ao revisar, passe por todas as categorias. A revisão termina quando cada arquivo alterado foi checado contra cada regra aplicável e cada violação foi corrigida ou listada com o motivo de ficar.
4. Quando uma regra conflitar com um padrão já consolidado no projeto, siga o projeto e aponte o conflito.
5. Toda mudança precisa ser retrocompatível com a versão anterior em produção (`arch-backward-compatible`).
6. Termine com `tsc --noEmit` e lint sem erros. Crie os testes, mas deixe a execução para o usuário: informe quais testes foram criados e o comando para rodá-los.

## Categorias por prioridade

| Prioridade | Categoria | Impacto | Prefixo |
|---|---|---|---|
| 1 | Estrutura e fronteiras | CRITICAL | `arch-` |
| 2 | Env e validação | CRITICAL | `env-`, `http-` |
| 3 | Dados | CRITICAL | `data-` |
| 4 | Cache e busca | HIGH | `cache-`, `search-` |
| 5 | Código limpo e tipos | HIGH | `clean-`, `ts-` |
| 6 | Testes | HIGH | `test-` |
| 7 | Infra e mídia | MEDIUM | `docker-`, `img-` |

## Referência rápida

Cada regra completa, com exemplo errado e certo, está em `rules/<id>.md`.

### Estrutura (`arch-`)
- `arch-vertical-slice`: Vertical slice: uma pasta por caso de uso
- `arch-thin-routes`: Rota só roteia; regra fica no handler do caso de uso
- `arch-dependency-injection`: Dependências injetadas em factory, composição na raiz
- `arch-backward-compatible`: Mudanças retrocompatíveis
- `arch-error-types`: Erros de negócio tipados, exceção só para o inesperado

### Env e validação (`env-`, `http-`)
- `env-zod-validation`: Variáveis de ambiente validadas com zod na inicialização
- `http-validation-hooks`: Validação na borda com schema zod e hooks reutilizáveis
- `http-error-handler`: Um error handler global

### Dados (`data-`)
- `data-drizzle-migrations`: Migrations com Drizzle, sem índices desnecessários
- `data-repository-transaction`: Repository por agregado, transação decidida pelo caso de uso
- `data-atomic-operations`: Operações atômicas e seguras sob concorrência
- `data-after-commit-effects`: Efeitos externos só depois do commit

### Cache e busca (`cache-`, `search-`)
- `cache-redis-aggregated-reads`: Redis para leituras que juntam várias consultas
- `search-opensearch`: Busca no OpenSearch, banco continua sendo a fonte da verdade

### Código limpo e tipos (`clean-`, `ts-`)
- `clean-simple-names`: Nomes simples e curtos
- `clean-english-only`: Tudo em inglês no código
- `clean-no-comments`: Sem comentários
- `clean-inline-array-methods`: filter/map/reduce inline, sem helpers de uma linha
- `clean-early-return`: Early return
- `ts-strict-types`: TypeScript estrito, tipos derivados do zod

### Testes (`test-`)
- `test-vitest-unit`: Teste unitário de handler com Vitest
- `test-self-explanatory`: Testes se explicam pelo nome, sem comentário
- `test-testcontainers-e2e`: Integração e e2e com Testcontainers

### Infra e mídia (`docker-`, `img-`)
- `img-sharp`: Imagens processadas com sharp, em stream e com limites
- `docker-compose-dev`: Docker: imagem enxuta e compose com as dependências
