---
title: Calcule valores derivados durante o render
impact: CRITICAL
tags: state, useEffect, derived-state
---

## Calcule valores derivados durante o render

Um valor que pode ser calculado a partir de props ou state é uma expressão no corpo do componente. Guardar esse valor em state e sincronizar com `useEffect` gera um render extra com dado velho e abre espaço para os dois saírem de sincronia.

**Errado:**

```tsx
const [fullName, setFullName] = useState('')
useEffect(() => {
  setFullName(`${firstName} ${lastName}`)
}, [firstName, lastName])

const [visible, setVisible] = useState<Todo[]>([])
useEffect(() => {
  setVisible(todos.filter((t) => !t.done))
}, [todos])
```

**Certo:**

```tsx
const fullName = `${firstName} ${lastName}`
const visible = todos.filter((t) => !t.done)
```

Derivação com regra (várias condições, validação) fica no controller hook, não no JSX (`arch-controller-hook`). Se o cálculo for caro de verdade (medido), envolva em `useMemo`. Veja `perf-memo-on-evidence`.

Para resetar state quando uma prop muda, use `key` no componente pai (`<Profile key={userId} />`), não um effect.
