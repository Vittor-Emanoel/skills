---
title: Testes se explicam pelo nome, sem comentário
impact: HIGH
tags: testing, readability
---

## Testes autoexplicativos

O nome do teste descreve o comportamento (`'rejects a negative quantity'`), em inglês, e o corpo tem preparar, executar e verificar sem comentários. Dado de teste que importa para o resultado aparece no teste; o resto vem de builders (`pendingOrder()`).

**Errado:**

```ts
it('works', async () => {
  // arrange
  const o = { id: '1', s: 'p', t: 10 }
  // act
  const r = await fn(o)
  // assert
  expect(r).toBeTruthy()
})
```

**Certo:**

```ts
it('rejects an order with a negative quantity', async () => {
  const body = orderBody({ items: [{ productId: id(), quantity: -1 }] })

  const response = await app.inject({ method: 'POST', url: '/orders', payload: body })

  expect(response.statusCode).toBe(400)
})
```
