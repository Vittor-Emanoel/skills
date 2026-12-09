---
title: Código autoexplicativo, sem comentários
impact: CRITICAL
tags: comments, readability
---

## Sem comentários

O código se explica pelos nomes e pela estrutura. Quando um trecho parece precisar de comentário, renomeie a variável ou extraia um nome. Comentários que narram o código envelhecem errado e viram ruído.

**Errado:**

```tsx
// Filter only active users
const activeUsers = users.filter((user) => user.active)

// Handle form submit
async function handleSubmit() {
  // Call the API
  await createUser(values)
  // Show success toast
  toast.success('User created')
}

{/* Header section */}
<header>...</header>
```

**Certo:**

```tsx
const activeUsers = users.filter((user) => user.active)

async function handleSubmit() {
  await createUser(values)
  toast.success('User created')
}

<header>...</header>
```

Exceção: uma linha explicando um *porquê* que o código não consegue mostrar (workaround de bug de lib com link da issue, regra de negócio contraintuitiva), sempre em inglês. Testes nunca têm comentários (`test-self-explanatory`).
