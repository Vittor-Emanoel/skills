---
title: Nomes simples e curtos
impact: HIGH
tags: naming
---

## Nomes simples

Nome curto que diz o que a coisa é. Contexto já dado pelo arquivo, pasta ou tipo não se repete no nome.

**Errado:**

```ts
const filteredActiveUsersWithValidSubscription = users.filter(isActiveWithSubscription)
async function handleCreateNewOrderForCustomerRequest() {}
```

**Certo:**

```ts
const active = users.filter((u) => u.active && u.subscription)
async function createOrder() {}
```

Siga as convenções do projeto para casing e prefixos; em arquivos novos use `camelCase` para valores, `PascalCase` para tipos e `kebab-case` para nomes de arquivo.
