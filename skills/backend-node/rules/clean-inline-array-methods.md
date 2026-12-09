---
title: filter/map/reduce inline, sem helpers de uma linha
impact: HIGH
tags: readability
---

## Transformação inline

`filter`, `map`, `find` e `reduce` curtos ficam inline no ponto de uso. Função auxiliar só se justifica quando é reutilizada em vários lugares e mora num `utils` compartilhado.

**Errado:**

```ts
const isPaid = (o: Order) => o.status === 'paid'
const toTotal = (o: Order) => o.total
const readNumber = (v: unknown) => Number(v)
const total = orders.filter(isPaid).map(toTotal).reduce(sum, 0)
```

**Certo:**

```ts
const total = orders.filter((o) => o.status === 'paid').reduce((acc, o) => acc + o.total, 0)
```
