---
title: Teste unitário de handler com Vitest
impact: HIGH
tags: vitest, testing
---

## Testes unitários

Todo handler de caso de uso, função de domínio e hook novo sai com teste Vitest. As dependências de I/O entram por injeção (`arch-dependency-injection`) e são substituídas por fakes simples ou `vi.fn()`. O teste verifica o resultado e o efeito observável, não a ordem interna das chamadas.

**Errado:**

```ts
it('test 1', async () => {
  vi.mock('../../shared/db')
  await createOrder(body)
  expect(db.insert).toHaveBeenCalledTimes(1)
})
```

**Certo:**

```ts
describe('cancelOrder', () => {
  it('returns not found when the order does not exist', async () => {
    const cancel = makeCancelOrder({ orders: fakeOrders([]), clock })

    await expect(cancel({ id: 'missing' })).rejects.toMatchObject({ code: 'order_not_found' })
  })

  it('cancels a pending order', async () => {
    const orders = fakeOrders([pendingOrder()])
    const cancel = makeCancelOrder({ orders, clock })

    const result = await cancel({ id: pendingOrder().id })

    expect(result.status).toBe('canceled')
  })
})
```

Cubra o caminho feliz e cada erro que o handler pode lançar. Use `it.each` para o mesmo comportamento com entradas diferentes. Crie os testes, mas não rode a suíte: informe quais foram criados e o comando para rodá-los.
