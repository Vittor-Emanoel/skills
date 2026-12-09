---
title: Nomes curtos e diretos, no vocabulário do domínio
impact: CRITICAL
tags: naming, readability
---

## Nomes simples

Nomeie variáveis, funções, componentes e arquivos com a palavra mais curta que diga o que a coisa é, usando o vocabulário que o domínio já usa. Nomes longos com sufixos técnicos empilhados (`Manager`, `Handler`, `Data`, `Info`, `Wrapper`, `Container`) e qualificadores redundantes deixam o código mais pesado de ler e não acrescentam informação.

**Errado:**

```tsx
const filteredActiveUserListData = users.filter((user) => user.active)
function handleUserProfileModalOpenStateChange() {}
function TransactionListItemCardWrapperContainer() {}
const isCurrentlyLoadingTransactionsDataFromServer = isPending
```

**Certo:**

```tsx
const activeUsers = users.filter((user) => user.active)
function openProfile() {}
function TransactionCard() {}
const isLoading = isPending
```

O escopo define o tamanho: dentro de um componente `Transactions`, `items` basta. Booleanos começam com `is`/`has`/`can`. Handlers passados como prop seguem `onX`, e a implementação local segue `handleX`.
