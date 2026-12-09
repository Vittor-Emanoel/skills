---
title: Sem comentários
impact: HIGH
tags: comments
---

## Sem comentários

O código se explica pelos nomes e pela estrutura. Se um trecho parece precisar de comentário, renomeie ou extraia um nome. Vale também para JSDoc que repete o nome e para testes, que nunca têm comentário.

**Errado:**

```ts
// get the user
const user = await users.findById(id)

// check if user exists
if (!user) throw new NotFoundError('user_not_found')
```

**Certo:**

```ts
const user = await users.findById(id)
if (!user) throw new NotFoundError('user_not_found')
```

Exceção: uma linha em inglês explicando um porquê que o código não mostra (workaround com link de issue).
