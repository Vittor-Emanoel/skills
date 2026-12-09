---
title: Todo o código em inglês
impact: CRITICAL
tags: naming, language, i18n
---

## Código em inglês

Identificadores, nomes de arquivo, mensagens de erro, logs, descrições de teste e chaves de i18n são escritos em inglês, mesmo quando a conversa ou o produto é em português.

**Errado:**

```ts
const listaDePedidos = pedidos.filter((p) => p.ativo)
throw new Error('Usuário não encontrado')
it('deve exibir mensagem de erro', () => {})
```

**Certo:**

```ts
const orders = allOrders.filter((order) => order.active)
throw new Error('User not found')
it('shows an error message when the request fails', () => {})
```

Texto que o usuário final vê em outro idioma fica nos arquivos de tradução (`i18n-no-hardcoded-copy`), nunca no código.
