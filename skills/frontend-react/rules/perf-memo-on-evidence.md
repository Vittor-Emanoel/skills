---
title: useMemo, useCallback e memo só com motivo concreto
impact: MEDIUM
tags: performance, memo, useCallback, react-compiler
---

## Memo com motivo concreto

Envolver tudo em `useMemo`/`useCallback` adiciona ruído, deps para manter e custo de comparação, e quase nunca muda nada: o filho re-renderiza do mesmo jeito se não for `memo`. Se o projeto usa React Compiler, a memoização já é automática e a manual sobra.

**Errado:**

```tsx
const total = useMemo(() => price * qty, [price, qty])
const handleClick = useCallback(() => setOpen(true), [])
return <button onClick={handleClick}>{total}</button> // <button> não é memo
```

**Certo:**

```tsx
const total = price * qty
return <button onClick={() => setOpen(true)}>{total}</button>
```

Memoize quando existir um destes motivos:

- cálculo caro medido (filtrar/ordenar milhares de itens, parse pesado);
- valor passado para um filho `memo` ou usado como dep de um effect que não deve rodar de novo;
- referência estável exigida por uma lib (ex.: `columns` de uma tabela).

Para lista longa, virtualize (`@tanstack/react-virtual`) antes de espalhar `memo`.
