---
title: setState baseado no anterior usa a forma funcional
impact: CRITICAL
tags: state, setState, closures
---

## setState baseado no anterior usa a forma funcional

Quando o próximo valor depende do atual, passe uma função para o setter. Ler o state da closure pega um valor velho em callbacks assíncronos, timers e chamadas em sequência, e obriga a colocar o state nas deps de `useCallback`.

**Errado:**

```tsx
setCount(count + 1)
setCount(count + 1) // incrementa 1, não 2

setItems([...items, newItem]) // dentro de um await ou setTimeout
```

**Certo:**

```tsx
setCount((c) => c + 1)
setItems((prev) => [...prev, newItem])
```

Atualize sempre de forma imutável (`map`, `filter`, spread, `toSorted`). Nunca mute o objeto do state e chame o setter com a mesma referência.
