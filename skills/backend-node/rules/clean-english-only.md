---
title: Tudo em inglês no código
impact: CRITICAL
tags: naming
---

## Inglês em todo o código

Identificadores, mensagens de erro, logs, nomes de teste, chaves de env e nomes de tabela ficam em inglês. Português só em texto de produto que o usuário final lê, e esse texto vem de i18n.

**Errado:**

```ts
const pedidoCancelado = await cancelarPedido(id)
throw new Error('Pedido não encontrado')
it('deve cancelar o pedido', () => {})
```

**Certo:**

```ts
const canceled = await cancelOrder(id)
throw new NotFoundError('order_not_found')
it('cancels a pending order', () => {})
```
